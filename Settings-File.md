# Settings File

| Type | Key | Default | Description |
| ----------- | ----------- | ----------- | ----------- |
| String | mode | "local" | Sets the operating mode of the application |
| String | logDir* | null | Sets where the log files are kept |
| String | serverAddr | null | Sets the server address (Remote connection only) |
| int | serverPort | 23235 | Sets the server port (Server / Remote connection) |
| int | fileRefresh | 40 | How often the application should check for Arma3 restarts |
| int | tickRate | 25 | How often the Arma3 log should be checked |
| boolean | forceSystem* | false | If to force System IO (for CMD / Linux Headless) |
| boolean | forceTerminal* | false | If to force a terminal window (General desktop os) |

### Type information
String: A string of characters.  
int: Between -2147483648 and 2147483647.  
boolean: true, false, 1, 0, y, n.  

### Value detection
* logDir: The system will attempt to detect the log directory before asking the user
* forceSystem / forceTerminal: Will be auto detected unless either has been set to true.