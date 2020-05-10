<!---
WhiteBeam Client

Open source EDR with application whitelisting

Copyright 2020, WhiteBeam Security, Inc.
--->
<img src="https://raw.githubusercontent.com/gist/noproto/f858188c6201b9a7e4ac99157c2546ba/raw/f34a53aa2fc2ea6c3af8a26af43385719318640f/WhiteBeamShield.svg" alt="WhiteBeam Logo" align="right" width="15%"/>
<p align="left">
<img src="https://gist.githubusercontent.com/noproto/f858188c6201b9a7e4ac99157c2546ba/raw/37f3b631bbea096926d28cebdcee15654f6fe847/WhiteBeamTextOnly.svg" alt="WhiteBeam">
<br>
Open source EDR: Wiki
<br><br><br>
<a href="https://github.com/WhiteBeamSec/WhiteBeam/releases" title="Releases"><img src="https://img.shields.io/github/v/tag/WhiteBeamSec/WhiteBeam.svg?style=for-the-badge&label=release&color=blue" alt="Latest Release"></a>
<a href="https://github.com/WhiteBeamSec/WhiteBeam/blob/master/LICENSE.md" title="License"><img src="https://img.shields.io/badge/LICENSE-CC--BY--NC-blue?style=for-the-badge" alt="CC-BY-NC 4.0 Licensed"></a>
<a href="https://github.com/WhiteBeamSec/WhiteBeam/security/policy" title="Security"><img src="https://img.shields.io/badge/bounty-$5K-green?style=for-the-badge" alt="Bounty $5K"></a>
<a href="https://discord.gg/GYSVqYx" target="_blank" title="Chat"><img src="https://img.shields.io/discord/641744447289294859?style=for-the-badge" alt="Chat"></a>
</p>

---

# Overview

WhiteBeam is a cross platform, slim, secure, and open source EDR (Endpoint Detection and Response) program featuring application whitelisting. Core principles of our community-based solution are:

1. **Given enough eyes, all bugs are shallow**:
The WhiteBeam client, protocol, and configuration are not obscured. We have identified multiple critical zerodays in leading closed source EDR software that bypass enforcement and/or permit local privilege escalation through the EDR client itself.
We encourage hacking WhiteBeam. We have a bug bounty challenge server, run honeypots with WhiteBeam, and work alongside researchers to discover vulnerabilities. For more information, see the [Security Policy](https://github.com/WhiteBeamSec/WhiteBeam/security/policy).

2. **WhiteBeam is free for non-commercial use**:
The WhiteBeam client and managed solution is free (for non-commercial use) and works with local configuration.
We separately offer an enterprise management server and support plans for WhiteBeam.

3. **Library interposition is the most effective way to stop malware**:
Leading EDR software commonly runs at the kernel level. This increases the attack surface of battle tested kernel code, requires the vendor to publish updated versions for each kernel release (which can take months delaying security fixes), and risks kernel instability. We've tested multiple security products, which fail to detect and/or prevent bypasses from taking place. Outside of the kernel, bcc/eBPF/uprobes introduce fundamental race conditions between the event of the malware being executed and when the security software can respond.