# BasicDNC

Send programs to CNC machines, and get them back, over RS232. For 64-bit Windows.

**[Download the latest installer](https://github.com/MysticFrog/BasicDNC-release/releases/latest)**
(choose the file ending in `-setup.exe`)

![BasicDNC sending a program to one machine while receiving from another](images/main-window.png)

- **Whole file**: load a program into the control's memory.
- **Drip feed**: run a program too big for the control's memory.
- **Receive**: save programs sent from the machine, named by their O number.
- **Remote request**: let the operator call up a program from the control.
- **Hot folder**: drop a file in a folder and it is sent.
- **Transfer log**: what was sent, when, and by whom.

The interface is available in English, German, French, Italian, Spanish, Dutch,
Chinese, Japanese, Korean and Thai.

> [!WARNING]
> Check every program at the control and prove it out before cutting. RS232 can
> lose or corrupt data, and a transfer marked *completed* does not prove that
> the program arrived correctly.

## Contents

1. [Install](#1-install)
2. [Add a machine](#2-add-a-machine)
3. [Send a program](#3-send-a-program)
4. [Receive a program](#4-receive-a-program)
5. [Let the machine ask for a program](#5-let-the-machine-ask-for-a-program)
6. [Hot folder](#6-hot-folder)
7. [Transfer log](#7-transfer-log)
8. [Licence](#8-licence)
9. [Troubleshooting](#9-troubleshooting)
10. [Backup, updating and removing](#10-backup-updating-and-removing)

## 1. Install

You need a 64-bit Windows PC, a serial port or USB serial adapter, and a cable
wired for your control.

1. Download the `-setup.exe` file and run it. Windows may warn about an
   unrecognised app; check that you downloaded it from this page before you
   continue.
2. Accept the terms and choose where to install. Installing for **Just me**
   does not need administrator rights.
3. Leave **Add BasicDNC to the Explorer "Send to" menu** ticked if you want to
   send files by right-clicking them.
4. Start BasicDNC and accept the terms of use. No port is opened until you do.

## 2. Add a machine

Choose **Machines > Add from starter** and pick the closest match. For an
unknown control, use **Generic 9600 8N1 XON/XOFF**.

![The Add from starter menu](images/add-from-starter.png)

Starters are a starting point only. Check each setting against the control's
own parameters.

![Name, port and serial settings for a machine](images/machine-serial.png)

1. Enter a **Name**.
2. Choose the **Port** the machine is wired to. For a USB adapter, tick
   **Follow this USB adapter if it moves**, so it still works if Windows gives
   it another COM number.
3. Set **Baud**, **Data bits**, **Parity** and **Stop bits** to match the
   control exactly.
4. Under **Sending**, choose the mode and handshake. **XON / XOFF** is the usual
   handshake.
5. Under **Receiving**, choose the **Save to** folder.
6. Click **Save**.

Hold the pointer over any setting to see what it does.

The circle beside each machine shows its state:

| Circle | Meaning |
|---|---|
| Green | A transfer is running |
| Hollow | The port is present and idle |
| Hollow with a line through it | The port is not on this PC |

## 3. Send a program

1. Get the control ready to receive.
2. Choose **File > New transfer**, or drag the file onto the window.
3. Choose the machine. Leave **Mode** as it is to use the machine's own setting.
4. Click **Send**.

![The New transfer window with the mode list open](images/new-transfer.png)

| Mode | Use it when |
|---|---|
| **Whole file** | The program fits in the control's memory |
| **Drip feed** | The program is too big, so the machine cuts as it reads |

Click a transfer to see the program and how far it has got. Use **Pause**,
**Resume** and **Stop** to control it. If you stop a drip feed, the machine is
left part way through the program.

From Explorer, right-click a program, choose **Send to > BasicDNC**, then choose
the machine.

If the cable is disconnected part way through, the transfer fails. Check the
program at the control before you run it, or send it again.

## 4. Receive a program

1. Check that **Watch this port for incoming programs** is ticked for the
   machine.
2. Punch or send the program from the control. There is nothing to press on the
   PC.

![Receiving and Remote request settings](images/machine-receive-remote.png)

BasicDNC saves the file when it sees the closing `%`, or when the line has been
quiet for the **Idle timeout**. The file is named from its O number. If that
name is already used, a number is added, so the older file is kept.

If the control pauses for a long time while sending, raise **Idle timeout** so
that the program is not split into two files.

## 5. Let the machine ask for a program

1. Edit the machine and tick **Send a program when the machine asks for it**.
2. Choose the **Program folder**.
3. Leave **Request framed by** empty if the control sends the program name on a
   line by itself.
4. Click **Save**.

When the control sends `O1234`, or just `1234`, BasicDNC looks in that folder
for a matching file such as `O1234.nc` and sends it. It never sends a file from
outside the folder.

## 6. Hot folder

Edit the machine, tick **Hot folder** and choose a folder. While BasicDNC is
open, any file you put there is sent to that machine and then moved into a
`sent` folder inside it.

- Files put there while BasicDNC is closed are **not** sent.
- Give each machine its own folder.
- A file goes as soon as the port is free, so use this only where the control is
  ready to receive.

## 7. Transfer log

Choose **View > Transfer log** to see each transfer, its result, and who was
signed in to Windows at the time.

![The transfer log](images/transfer-log.png)

## 8. Licence

BasicDNC is free to use with **one machine and one transfer at a time**, with no
time limit. A licence removes both limits. It is a one-off purchase for one PC.

**A licence works only on the PC it was issued for.** It cannot be moved to
another PC, so buy it from the PC that will run BasicDNC.

![The licence section of the About window](images/licence.png)

1. **On the PC that needs the licence**, choose **Help > About BasicDNC**.
2. Click **Buy a licence** and pay in your browser. If you were given a voucher
   code, enter it on the payment page.
3. Your licence file is emailed to you. Save it on that PC.
4. Go back to **Help > About BasicDNC**, click **Install licence** and choose the
   file.

If the PC has no internet, click **Save request file** and email that file to
[licences@monkeyco.net](mailto:licences@monkeyco.net) from another computer.

## 9. Troubleshooting

| What you see | What to check |
|---|---|
| Port shown as **absent** | Is the adapter plugged in, and its driver installed? Is it on another COM number? |
| **Cannot open** the port | Another program may be using it. Close other DNC or terminal software. |
| Garbled text or read errors | Baud, data bits, parity and stop bits must match the control. |
| **Waiting: machine sent XOFF** | The control asked for a pause. This is normal if it clears by itself. |
| **Waiting: no XON yet** | Put the control into receive mode, or turn off **Wait for first XON**. |
| **Waiting: machine not ready (CTS)** | The cable may not have the RTS/CTS wires. Try XON / XOFF with **Hardware flow control** set to **None**. |
| Nothing happens at all | Check that the cable is wired for your control. Some need a crossed (null modem) cable. |
| Characters missing | Check the handshake. If the control still cannot keep up, add a **Line delay**. |
| One program saved as two files | Raise **Idle timeout**. |
| A second machine does not start | The free version runs one machine. Two machines also cannot share a COM port. |

**To test the PC and cable without a machine:** join pins 2 and 3 at the far end
of the cable, tick **Loopback test** for that machine and send a small program.
The same program should come back and be saved. Remove the link and untick
**Loopback test** afterwards.

Still stuck? Email [licences@monkeyco.net](mailto:licences@monkeyco.net) with the
BasicDNC version from **Help > About BasicDNC**, the make and model of the
control, and the exact message shown.

## 10. Backup, updating and removing

**Back up:** copy the folder `%LOCALAPPDATA%\BasicDNC`. It holds your machine
settings, transfer log and licence. The licence in the backup works only on the
same PC.

**Copy a CNC machine's settings to another PC:** use **File > Export selected
machine**, then **File > Import machine profile** on the other PC. This does not
copy the licence. The other PC runs the free version unless it has its own
licence.

**Update:** close BasicDNC and run the new installer. Your machines, log and
licence are kept.

**Remove:** use **Installed apps** in Windows Settings. Your machines, log and
licence are kept unless you tick the box to remove them.

**Command line:** to send a file from a script or shortcut, name the machine as
it appears in BasicDNC:

```powershell
& "$env:LOCALAPPDATA\Programs\BasicDNC\BasicDNC.exe" --machine "Haas VF2" "C:\CNC\Programs\O1234.nc"
```

---

BasicDNC is licensed, not sold. All rights reserved. The terms of use and
open-source licences are in **Help > About BasicDNC**. Screenshots use example
machines and programs.
