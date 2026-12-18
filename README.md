# SMS Notification Sender

A small Windows Forms application that sends the same SMS notification to every phone number stored in a SQL Server table. Messages are sent through a GSM modem connected to a serial (COM) port, using standard AT commands.

## Features

- Reads the recipient list from the `NUMS` table (column `numero`) of a SQL Server database
- Sends the text typed in the "Message" box to each number as an SMS
- Uses the GSM modem text mode (`AT+CMGF=1`) and `AT+CMGS` to send each message over the serial port

## Tech Stack

- C# / Windows Forms, .NET Framework 4.5
- `System.IO.Ports.SerialPort` for the modem connection
- Microsoft SQL Server (`System.Data.SqlClient`)
- The project also references the `WhatsAppApi` library, which is not used for sending in the current code

## Project Structure

```
notification_whatsapp.sln
notification_whatsapp/
  Program.cs        Entry point and SQL Server connection
  Form1.cs          Main form and SMS sending logic
  App.config
```

## Getting Started

### Prerequisites

- Windows with Visual Studio
- .NET Framework 4.5
- A GSM modem (or a phone that accepts AT commands) connected to a COM port
- A SQL Server database containing a `NUMS` table with a `numero` column

### Setup

1. Create the `NUMS` table and fill it with the phone numbers to notify.
2. Set your SQL Server connection string in `notification_whatsapp/Program.cs`.
3. The serial port is set to `COM5` in `Form1.cs`; change it to the port your modem uses.
4. Make sure the `WhatsAppApi` assembly referenced by the project is available, or remove the reference.
5. Open `notification_whatsapp.sln` in Visual Studio and run the project.

## Usage

Type the message in the **Message** box and click **Send**. The application loops through all numbers in the `NUMS` table and sends the message to each one through the modem. The "to" field is not used by the current sending logic.
