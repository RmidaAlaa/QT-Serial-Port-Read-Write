# Qt Serial Port Read/Write

> Two minimal Qt Widgets apps for testing a serial link: the writer opens every available port and sends "Hello World", the reader opens every available port and shows what arrives in a label.

## Why this repo

Before building a full GUI on top of a serial device, it helps to check that the cable, the driver and the port settings work. These two small apps do just that with the Qt Serial Port module, and print each port's details (name, description, manufacturer, baud rate, data bits, stop bits, parity, flow control) to the debug console.

## The two apps

| App | Folder | On start | When data arrives |
|-----|--------|----------|-------------------|
| Serial Write | `serialWrite/` (`serialGui.pro`) | Opens each available port read/write and writes `Hello World` once | Shows the bytes in the window label |
| Serial Read | `serialRead/` (`serialRead.pro`) | Opens each available port read/write | `receiveMsg()` shows the bytes in the window label and the console |

Both apps use the port's default settings (`QSerialPort` defaults: 9600 baud, 8 data bits, no parity, 1 stop bit, no flow control).

## Architecture

```mermaid
flowchart LR
    subgraph W["serialWrite app"]
        WE["MainWindow()<br/>enumerate ports"] --> WO["QSerialPort::open<br/>(each port)"]
        WO --> WW["write(&quot;Hello World&quot;)"]
    end
    subgraph R["serialRead app"]
        RE["MainWindow()<br/>enumerate ports"] --> RO["QSerialPort::open<br/>(each port)"]
        RO -- "readyRead signal" --> RM["receiveMsg()<br/>readAll → label"]
    end
    WW -- "serial cable / USB-serial adapters" --> RO
```

```mermaid
sequenceDiagram
    participant Rd as serialRead
    participant L as Serial link
    participant Wr as serialWrite
    Note over Rd: start first, port opened, readyRead connected
    Wr->>Wr: list ports, open each
    Wr->>L: "Hello World"
    L->>Rd: bytes
    Rd->>Rd: readyRead → receiveMsg()
    Rd->>Rd: label.setText(bytes)
```

## Tech stack

- C++11, Qt 5 Widgets
- Qt Serial Port (`QSerialPort`, `QSerialPortInfo`)
- qmake projects, Qt Creator

## Build and run

Requirements: Qt 5.12 or newer with the **Qt Serial Port** module, and two serial ports linked together (two PCs with a null-modem cable, two USB-serial adapters cross-wired, or a virtual pair such as `socat` on Linux or com0com on Windows).

1. Open `serialRead/serialRead.pro` in Qt Creator and run it.
2. Open `serialWrite/serialGui.pro` in Qt Creator and run it.
3. The reader window shows `Hello World`.

From the command line:

```bash
cd serialRead && qmake && make && ./serialRead
cd ../serialWrite && qmake && make && ./serialGui
```

## Limitations

- Each app keeps a single global `QSerialPort*`, so when several ports exist, only the last one opened is read from in the slot.
- The `.pro.user` files are Qt Creator settings from the original machine; Qt Creator recreates them if they don't match your kits.

## Project structure

```
├── serialRead/
│   ├── main.cpp
│   ├── mainwindow.cpp/.h/.ui   # Opens ports, receiveMsg() slot
│   └── serialRead.pro
└── serialWrite/
    ├── main.cpp
    ├── mainwindow.cpp/.h/.ui   # Opens ports, writes "Hello World"
    └── serialGui.pro
```

## Author

**Ala Rmida** – [GitHub](https://github.com/RmidaAlaa)
