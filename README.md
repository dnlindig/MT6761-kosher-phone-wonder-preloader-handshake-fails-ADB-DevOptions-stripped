# MT6761-kosher-phone-wonder-preloader-handshake-fails-ADB-DevOptions-stripped
Hey all — hoping someone's seen this before or can point me in the right direction.

Device: Wonder Phone (kosher/feature phone), FCC ID 2BG82-WONDER-PHONE (https://fccid.io/2BG82-WONDER-PHONE/Internal-Photos/Internal-Photos-7530184) (full teardown photos available there if useful)

Hardware:

SoC: MediaTek MT6761V (Helio A22)
PMIC: MT6357MRV
WiFi/BT: MT6631N
eMMC: Samsung KMDE60013B
Board: P61-MB-V1.1, dated 20230816

What I've tried:

mtkclient (latest), both BROM-mode (vol up+down held) and preloader-mode (no buttons held) — both give a consistent "Handshake failed, retrying..." loop that never resolves, even left running 60+ seconds
ADB: disabled/stripped at OS level, not just USB debugging — Settings → About → Build Number tap does nothing (no toast, no counter), suggesting Developer Options was compiled out entirely, not just policy-restricted
Engineering codes (*#*#3646633#*#* etc.) just redirect to the same (non-functional) Developer Options path
Full battery pull + reconnect, no change

Goal: Just trying to get a full raw flash backup before I do any further ROM work, in case I brick it. Not trying to bypass anything malicious — just want a safety net.

Given MT6761 is normally trivial for mtkclient, this really looks like a custom/modified preloader specific to this vendor's kosher build. Has anyone seen this specific board (P61-MB-V1.1) or a similarly locked-down kosher phone? Would love to know if there's a known preloader dump, or if test points are genuinely the only way in on this one.

Thanks in advance 🙏
