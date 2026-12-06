# Reliable UDP Transport

A TCP-style reliable file transfer built on top of plain UDP datagrams in Java 21.
The sender splits a file into 1000-byte segments and gets every byte to the
receiver in order, through a proxy that deliberately drops, delays, reorders,
and rate-limits packets.

The sender implements a sliding window with cumulative ACKs, Go-Back-N
retransmission on timeout, fast retransmit on three duplicate ACKs,
Jacobson/Karels RTT estimation with Karn's rule, and slow start plus AIMD
congestion avoidance.

Written case study: https://0x5h4mkp.github.io/projects/reliable-udp-transport.html

## What I built vs. what was provided

This was Project 2 in CSC 138 (Computer Networks) at Sacramento State, Fall 2026.

| File | Source |
|---|---|
| `sender.java`, the 8 transport methods: `sendStep`, `fillWindow`, `handleAck`, `handleAdvancingAck`, `handleDuplicateAck`, `handleTimeout`, `applyAckCredits`, `updateRtt` | Mine, written with AI assistance (see below) |
| `sender.java`, everything else: argument parsing, segmenting, socket I/O, the ACK reader thread, locking, log formats | Instructor-provided starter |
| `receiver.java`, `proxy.java`, `test-transfer.sh` | Instructor-provided, included so the repo runs as-is |

**AI disclosure.** The course allowed AI tools with citation. The transport
methods were written with Claude (Anthropic), as stated in the header of
`sender.java`. I ran the test checkpoints, read the traces, and studied the
code line by line for the course exam's code-assembly questions.

## Build and run

Requires Java 21 or newer. There is no build step: each file runs as a
single-source program.

Quick test (bash, Linux/macOS/Git Bash). The script starts a receiver and a
proxy, runs the sender, and compares the received bytes with the original:

```bash
# make a 48 KB test file (48 segments)
python3 -c 'from pathlib import Path; Path("long.bin").write_bytes(bytes(i % 251 for i in range(48000)))'

# drop data segment 16 once, 15 ms delay each way
MAX_WINDOW=8 bash test-transfer.sh long.bin --delay-ms 15 --drop-data-once 16
```

Manual run in three terminals (works in PowerShell too):

```bash
mkdir output
java --source 21 receiver.java 11001 output
java --source 21 proxy.java --listen-port 12001 --receiver-host 127.0.0.1 --receiver-port 11001 --delay-ms 15 --drop-data-once 16 --verbose
java --source 21 sender.java 127.0.0.1 12001 long.bin --transfer-id test-1 --max-window 8
```

Proxy impairment options: `--data-loss <pct>`, `--ack-loss <pct>`, `--delay-ms`,
`--jitter-ms`, `--reorder-percent`, `--reorder-extra-ms`, `--bandwidth-kbps`,
`--drop-data-once <seq>`, `--drop-ack-once <seq>`, `--seed`. Loss values are whole
percentages (`5`, not `0.05`).

## Sample output

Segment 16 is dropped once by the proxy. Three duplicate ACKs for 15 trigger a
fast retransmit of 16 only. The receiver discarded 17 to 23 while 16 was missing
(Go-Back-N), so a timeout then resends that flight. ACKs for resent segments carry
no RTT sample (Karn's rule).

```
ACK ack=15 rtt=34.005
DUP_ACK ack=15 count=1
DUP_ACK ack=15 count=2
DUP_ACK ack=15 count=3
FAST_RETRANSMIT seq=16
CWND cwnd=4 ssthresh=4 phase=congestion_avoidance
RESEND seq=16 reason=fast_retransmit
DUP_ACK ack=15 count=4
...
ACK ack=16
TIMEOUT base=17 resending=7 rto_before=100.000 rto_after=200.000
CWND cwnd=1 ssthresh=2 phase=slow_start
RESEND seq=17 reason=timeout
...
RESEND seq=23 reason=timeout
ACK ack=17
COMPLETE segments=48 retransmissions=8 time=647.105
PASS: received bytes match long.bin
```

Stress test with every impairment at once, run three times. All three passed
byte-for-byte, and each of the 48 segments had exactly one first-time `SEND`:

```
MAX_WINDOW=16 bash test-transfer.sh long.bin --delay-ms 20 --jitter-ms 10 \
    --data-loss 5 --ack-loss 5 --reorder-percent 10 --bandwidth-kbps 2000

STATS segments_sent=48 retransmissions=61 dup_acks=49 timeouts=22 final_cwnd=2 avg_rtt=62.539 total_time=13320.131
STATS segments_sent=48 retransmissions=46 dup_acks=36 timeouts=14 final_cwnd=4 avg_rtt=61.644 total_time=8071.602
STATS segments_sent=48 retransmissions=61 dup_acks=48 timeouts=22 final_cwnd=2 avg_rtt=64.012 total_time=15258.583
```

## Wire format

```
BEGIN <transfer-id> <filename> <segment-count> <md5>
DATA  <transfer-id> <seq> <base64 payload>
ACK   <transfer-id> <highest in-order seq>
END   <transfer-id>
```

ACKs count segments, not bytes: `ACK 15` means segments 0 through 15 arrived.

## Known limitations

- Go-Back-N throws away out-of-order segments, so a single loss can cost a
  whole window of resends. Selective repeat or SACK would resend only the gap.
- No receiver-advertised window (flow control); the sender is limited only by
  `cwnd` and `--max-window`.
- Payloads are Base64 text, which adds about 33% overhead per segment.
