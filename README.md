# Qt Serial Port Read/Write

Two small Qt apps to test serial communication between two machines: one sends messages, the other receives and displays them.

- `serialWrite` – sends data over the serial port
- `serialRead` – detects available ports and shows incoming data

## Tech
C++, Qt 5, QSerialPort.

## Run
1. Open `serialWrite/serialGui.pro` on one machine and `serialRead/serialRead.pro` on the other in Qt Creator (5.12 or newer).
2. Connect the two serial ports.
3. Run both apps.
