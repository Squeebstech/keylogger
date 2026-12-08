# Windows USB Registry Audit

This project contains a Windows utility for auditing USB and USB storage
devices recorded by the Windows registry. It also contains unrelated
keylogging and email-sending code in `Mykeylogger - Copy.py`.

**Only use the audit portion on systems you own or are authorized to inspect.**
Do not run the unmodified script to perform the audit: import and execution
pathways in the current file start keystroke capture and email-report threads.

## Audit Features

The audit functions:

- Read registry enumerator keys from `HKLM\SYSTEM\CurrentControlSet\Enum`
- Inspect both `USB` and `USBSTOR`
- Skip common `ROOT_HUB` entries
- Extract VID, PID, interface tag, instance ID, and serial number
- Distinguish pseudo serial numbers where possible
- Retrieve each device's `FriendlyName`
- Export the collected records to `usb_history.txt`

## Output

The default output file is `usb_history.txt`. Each device record contains fields
such as:

```text
device_instance_id:
enumerator:
vid:
pid:
interface_tag:
instance_id:
serial_number:
is_pseudo_serial:
friendly_name:
```

An example header for the file is:

```text
3 USB Devices Found
```

## Requirements

- Windows
- Python 3
- Access to the local machine registry
- Administrator privileges are recommended for complete registry visibility

## Safe Integration

To use the audit code without the keylogging or email-reporting behavior:

1. Copy only `parse_win_instance_id`, `get_subkeys`, `get_value`,
   `collect_registry_usb_devices`, `windows_check`, `admin_check`, and
   `export_usb_audit` into a dedicated audit script.
2. Add an explicit `main()` entry point guarded by
   `if __name__ == "__main__":`.
3. Remove the `pynput`, SMTP, keyboard-listener, and report-thread code.
4. Run and test the audit script locally before distributing it.

A safe audit entry point would call:

```python
devices = collect_registry_usb_devices()
export_usb_audit(devices)
print(f"Done! Saved {len(devices)} devices to usb_history.txt")
```

## Security and Privacy

- The registry may contain device identifiers and names for hardware previously
  or currently connected to the computer.
- Obtain authorization before collecting or sharing audit data.
- Do not commit or distribute the resulting `usb_history.txt` without reviewing
  it for sensitive information.
- Any email credentials used by the original file must be removed and revoked.
- The audit utility should remain local and consent-based.

## Limitations

- `USBSTOR` and `USB` registry entries do not necessarily prove every device was
  recently connected or used.
- Windows may generate pseudo serials or similar instance identifiers for some
  devices.
- Registry visibility and the available fields vary between Windows systems.

## Difference between audit and log

- audit reports information regarding hardware/usb inputs
- log reports information regarding keyboard/typed inputs

## Keylogger

- the keylogger uses from pynput import keyboard 
- we listen for when the keyboard is pressed when it is pressed it will get the key and append it to log
- we use EMAIL_ADDRESS and EMAIL_PASSWORD to send data from one computer to anther
- we have a TIME_INTERVAL which determines the amount of time between each email sent

## Emailing information

- make sure you have an app password setup for your email, do not use your regular password as this will not work.
- for help making a app password for gmail you can use https://support.google.com/mail/answer/185833?hl=en
- for help making a app password for outlook you can use https://support.microsoft.com/en-us/accounts-billing/manage/how-to-get-and-use-app-passwords

## Threading

- we opted to use threads so that we can have separate timers run without delaying the rest of the system
- the input, log report and audit report are all separate threads
- this also prevents the whole code from crashing given one part fails

## Debug
- we have a few left over debug commands pay them no mind they will not run unless you uncomment them

