# Device lab run nightly-20261231

## intake - https://automate-and-improve.github.io/?notrack

| Platform | Result | Screenshots |
|---|---|---|
| Windows Edge | ok (13/13) | 3 |
| Windows Chrome | ok (13/13) | 3 |
| Windows Firefox | ok (13/13) | 3 |
| Windows Chrome, phone size | ok (13/13) | 3 |
| macOS Safari | ok (13/13) | 3 |
| macOS WebKit as iPhone (interactive) | ok (13/13) | 3 |
| iPhone simulator (Mobile Safari) - iPhone 16 iOS-26-2 | ok (0/0) | 1 |
| Android emulator (Chrome) | **1 failed** (0/1) | 0 |
- Android emulator (Chrome) · start · emulator booted: kvm: crw-rw-rw- 1 root kvm 10, 232 Dec 31 12:37 /dev/kvm / 12:37:15 downloading system image / 12:37:49 download exit 0 / KVM (version 12) is installed and usable. / 12:37:50 phones: lab  / 12:37:50 emulator started / 12:39:50 device visible: exit 0 / 12:44:51 booted=0
- note (iPhone simulator (Mobile Safari) - iPhone 16 iOS-26-2): screenshot only: Mobile Safari in the simulator can be looked at, not steered
- note (iPhone simulator (Mobile Safari) - iPhone 16 iOS-26-2): Apple's driver could not steer the simulator (session not created: Could not create a session: The session timed out while connecting to a Safari instance. The following asynchronous operation timed out: Fi): screenshot only
