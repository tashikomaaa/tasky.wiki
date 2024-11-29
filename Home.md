
# Tasky Wiki

Welcome to the **Tasky** Wiki! Tasky is a simplified process manager designed to help you manage, monitor, and persist Node.js and other processes from the command line. Below you'll find documentation to help you get started and use the tool effectively.

## Features

- **Start, stop, and manage processes**: Launch and stop processes easily.
- **Real-time resource monitoring**: Monitor CPU and memory usage of running processes.
- **Real-time log viewing**: View and tail logs from running processes.
- **Persistent process information**: Process data is saved for easy tracking.
- **Lightweight and easy to use**: Built for developers who need a simple process management tool.

## Installation

### Clone the Repository

```bash
git clone https://github.com/tashikomaaa/tasky.git
cd tasky
```

### Install Dependencies

```bash
npm install
```

### Set Up Logs Directory

Make sure a `logs/` directory exists in the project folder:

```bash
mkdir logs
```

### Install Globally (Optional)

To install Tasky globally:

```bash
sudo npm install -g .
```

## Usage

Run Tasky from the command line:

```bash
tasky <command>
```

### Available Commands

- **Start a Process**: Start a new process by providing a name and script path.
  
    ```bash
    tasky start <name> <script>
    ```
    Example:
    ```bash
    tasky start my-app ./app.js
    ```

- **Stop a Process**: Stop a process by its PID.

    ```bash
    tasky stop <pid>
    ```

- **List Running Processes**: View all running processes.

    ```bash
    tasky list
    ```

- **Monitor a Process**: Monitor CPU and memory usage for a specific process.

    ```bash
    tasky monitor <pid>
    ```

- **View Real-Time Logs**: View real-time logs for a process.

    ```bash
    tasky logs <pid>
    ```

## Roadmap

Planned features for future versions:

- **Clustering Support**: Scale applications across multiple CPU cores.
- **Log Filtering and Search**: Improve log management.
- **Docker Integration**: Manage containerized processes.
- **API for Remote Control**: Manage processes remotely through an API.

## Contributing

We welcome contributions! To contribute:

1. Fork the repository.
2. Create a new branch for your feature or fix.
3. Submit a pull request with detailed explanations.

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/tashikomaaa/tasky/blob/main/LICENSE) file for details.

## Contact

For any questions, feel free to reach out to [Aldwin Moutarlier](mailto:tashikomaa@gmail.com).