
# Manual Keyboard Backlight Control on T2 MacBooks (macOS)

This guide explains how to build a small terminal utility for manually controlling the keyboard backlight brightness on Intel T2 MacBooks running macOS.

It also includes a LaunchAgent setup to automatically restore the keyboard backlight brightness on boot/login.

The instructions are intentionally designed as a simple copy-paste README so even inexperienced users can get everything working within a minute.

My original use case was a MacBook Pro A1990 with a replaced display assembly.

After the repair:

the camera stopped working
the ambient light sensor (ALS) stopped working
the keyboard backlight stopped working

This happens because Apple routes the camera, ALS and keyboard backlight control through a shared internal sensor path.

On macOS, the missing ALS caused the entire keyboard backlight feature stack to become disabled.

However, I noticed that the keyboard backlight still worked correctly under Linux, which indicated:

the keyboard backlight hardware was still functional
the PWM controller itself was still working
only Apple's higher-level sensor logic was failing

This utility directly controls the keyboard backlight PWM through the internal HID interface on macOS, bypassing the broken ALS logic entirely.

This should also work in cases where:

the ALS sensor is damaged
the ALS flex cable is damaged
the camera/ALS path is broken
the keyboard backlight controls disappeared from macOS settings

At minimum, this restores a functional manually controlled keyboard backlight.

## Install Homebrew if you do not already have it

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

## Install hidapi 

`brew install hidapi`

## Install headers

`perl -0pi -e 's/#include <hidapi\/hidapi.h>/#include <hidapi\/hidapi.h>\n#include <string.h>/' /tmp/kbdbacklight.c`

## Create actual code file in /temp
```
cat > /tmp/kbdbacklight.c <<'EOF'
#include <stdio.h>
#include <stdlib.h>
#include <hidapi/hidapi.h>

#define VID 0x05ac
#define PID 0x027c
#define STATE "/tmp/kbdbacklight.value"

int clamp(int v) {
    if (v < 0) return 0;
    if (v > 255) return 255;
    return v;
}

int send_value(int value) {
    value = clamp(value);

    hid_init();
    struct hid_device_info *devs = hid_enumerate(VID, PID);
    struct hid_device_info *cur = devs;

    int ok = 0;

    while (cur) {
        hid_device *h = hid_open_path(cur->path);
        if (h) {
            unsigned char buf[64] = {0};
            buf[0] = 0x01;
            buf[1] = value;

            int r = hid_send_feature_report(h, buf, sizeof(buf));
            if (r > 0) ok = 1;

            hid_close(h);
        }
        cur = cur->next;
    }

    hid_free_enumeration(devs);
    hid_exit();

    FILE *f = fopen(STATE, "w");
    if (f) {
        fprintf(f, "%d\n", value);
        fclose(f);
    }

    return ok ? 0 : 1;
}

int read_state(void) {
    FILE *f = fopen(STATE, "r");
    int v = 128;
    if (f) {
        fscanf(f, "%d", &v);
        fclose(f);
    }
    return clamp(v);
}

int main(int argc, char **argv) {
    int v = read_state();

    if (argc < 2) {
        return send_value(v);
    }

    if (!strcmp(argv[1], "set") && argc >= 3) {
        v = atoi(argv[2]);
    } else if (!strcmp(argv[1], "up")) {
        v += argc >= 3 ? atoi(argv[2]) : 32;
    } else if (!strcmp(argv[1], "down")) {
        v -= argc >= 3 ? atoi(argv[2]) : 32;
    } else if (!strcmp(argv[1], "off")) {
        v = 0;
    } else if (!strcmp(argv[1], "max")) {
        v = 255;
    }

    return send_value(v);
}
EOF
```

## Compile the file and install as a program in user folder

```
clang /tmp/kbdbacklight.c -lhidapi -o /tmp/kbdbacklight
sudo install -m 755 /tmp/kbdbacklight /usr/local/bin/kbdbacklight
```

Test:
```
kbdbacklight set 128
kbdbacklight up
kbdbacklight down
kbdbacklight off
kbdbacklight max
```

## Make persistent across boots
```
mkdir -p ~/Library/LaunchAgents

cat > ~/Library/LaunchAgents/local.kbdbacklight.plist <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
 "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>local.kbdbacklight</string>
  <key>ProgramArguments</key>
  <array>
    <string>/usr/local/bin/kbdbacklight</string>
    <string>set</string>
    <string>128</string>
  </array>
  <key>RunAtLoad</key>
  <true/>
</dict>
</plist>
EOF

launchctl unload ~/Library/LaunchAgents/local.kbdbacklight.plist 2>/dev/null
launchctl load ~/Library/LaunchAgents/local.kbdbacklight.plist
```
The KBD backlight will come automatically AFTER logging in.
You could also use a tool like bettertouchtool and make your own kbd brightness touchbar buttons as a substitute for the original buttons using:
```
kbdbacklight up 32
kbdbacklight down 32
```


