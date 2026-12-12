Epoch and node name: epoch 9, ext-09
Public pool address: -1:4eca7fd82bbb79c10a8d4fb8928044205158de4f293456c5b31c133d8d13a1a7
Election ID and observed UTC interval: 1797033600 (elections open 2026-12-11 12:00:00 UTC to close 2026-12-11 22:00:00 UTC; validation window 2026-12-12 00:00:00 UTC to 2026-12-13 00:00:00 UTC)
Pre-election head, wallet balance, free disk, memory and restarts: pre-election pool_balance=12681.784371084 TOS, frozen_stake=10002.1788215 TOS, total_balance=22683.963192584 TOS at 2026-12-11 12:01:18 UTC; host head seqno 955332 at 2026-12-12 11:01:50 UTC, 890G free disk, 14Gi available memory, NRestarts=0 on tos-testnet-validator (NRestarts=1 on tos-testnet-elections)
Stake acceptance (result and public receipt or coordinator reference): PASS - stake=10002.1788215 TOS confirmed in elector for election_id=1797033600 at 2026-12-11 12:01:58 UTC (sender_addr=-1:4eca7fd82bbb79c10a8d4fb8928044205158de4f293456c5b31c133d8d13a1a7, key_id=ZBC6kHT2uxee+1fgj4XlVcemum3hl+qvg/YEH243yfs=, adnl=237dJWaBtGVBuvkU7jlWwHkpKqguH+LuXIpIVawiDKY=, pool_balance after stake=2680.783596882 TOS, 20 participants)
Handover (result, key-block ID, active term and membership): PASS - entered active validation term 2026-12-12 00:00:00 UTC to 2026-12-13 00:00:00 UTC for election_id=1797033600 with validator key_id=ZBC6kHT2uxee+1fgj4XlVcemum3hl+qvg/YEH243yfs= (20 participants)
Previous stake recovery (result and receipt, if due): PASS - recover stake sent and confirmed at 2026-12-11 12:00:38 UTC (recover_amount=10637.597329736 TOS)
Read check (UTC, successes/20, median/p95, first and last heads): NOT RUN - not run for this term
Coordinated load window (if any, host observations before and after): NOT RUN - no coordinated load window in this term
Incident or unresolved item: none (transient getElectorState timeouts and upstream_unavailable RPC errors during non-election ticks recovered cleanly; node synced at seqno 955332)
Clock (check-clock.py line and its UTC time): PASS - clock ok: ntpd with 1 selected source, offset +0.866 ms (local minus NTP, limit 100 ms), NTPSynchronized=yes (2026-12-12 11:02:32 UTC)
