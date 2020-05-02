![WhiteBeam](https://gist.githubusercontent.com/noproto/ea7d62cd578afdd1bac2e96078c0e6b2/raw/cf895a5fef1f2295671653ece9155f4e1f0478e4/WhiteBeam.svg?sanitize=true)

# Overview

WhiteBeam is a cross platform, slim, secure, and open source EDR (Endpoint Detection and Response) program featuring application whitelisting. Core principles of our community-based solution are:

1. **Given enough eyes, all bugs are shallow**:
The WhiteBeam client, protocol, and configuration are not obscured. We have identified multiple critical zerodays in leading closed source EDR software that bypass enforcement and/or permit local privilege escalation through the EDR client itself.
We encourage hacking WhiteBeam. We have a bug bounty challenge server, run honeypots with WhiteBeam, and work alongside researchers to discover vulnerabilities. For more information, see the [Security Policy](https://github.com/WhiteBeamSec/WhiteBeam/security/policy).

2. **WhiteBeam is free**:
The WhiteBeam client and managed solution is free and works with local configuration.
We separately offer an enterprise management server and support plans for WhiteBeam.

3. **Library interposition is a better approach than LKM/LSM/bcc/eBPF/uprobes**:
Leading EDR software commonly runs at the kernel level. This increases the attack surface of battle tested kernel code, requires the vendor to publish updated versions for each kernel release (which can take months delaying security fixes), and risks kernel instability. We've tested multiple security products, which fail to detect and/or prevent bypasses from taking place. bcc/eBPF/uprobes in particular introduce race conditions between the event of the malware being executed and when the security software can respond.