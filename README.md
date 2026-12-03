# Qt Serial Port Read/Write

Two Qt applications to test serial communication between two devices: one sends data over a serial port, the other receives and displays it.

## Applications

| App | Folder | Role |
|-----|--------|------|
| Serial Write | `serialWrite/` | Opens the available serial ports and sends a message |
| Serial Read | `serialRead/` | Lists available ports, opens them and shows incoming data |

Both apps log port information to the console: name, description, manufacturer, baud rate, data bits, stop bits, parity and flow control.

## Tech Stack

- C++
- Qt 5 (Widgets, SerialPort)

## Project Structure

```
├── serialRead/
│   ├── main.cpp
│   ├── mainwindow.cpp/.h/.ui
│   └── serialRead.pro
└── serialWrite/
    ├── main.cpp
    ├── mainwindow.cpp/.h/.ui
    └── serialGui.pro
```

## Getting Started

### Requirements
- Qt 5.12 or newer with the **Qt Serial Port** module ([download](https://www.qt.io/offline-installers))
- Two computers (or two ports) connected with a serial cable or USB-serial adapters

### Run
1. Open `serialWrite/serialGui.pro` in Qt Creator on the first machine.
2. Open `serialRead/serialRead.pro` in Qt Creator on the second machine.
3. Connect the two serial ports.
4. Start the reader first, then the writer. The message appears in the reader.

## Author

**Ala Rmida** – [GitHub](https://github.com/RmidaAlaa)
