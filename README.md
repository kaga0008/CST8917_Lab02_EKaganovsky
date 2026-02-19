# CST8917 Lab 2 
## Elizabeth Kaganovsky (040956095)

VIDEO DEMO: https://youtu.be/3a18K839uxw 

### Prerequisites
- Visual Studio Code
- Azure Functions Extension for Visual Studio Code version 1.18.0
    - VERSION 1.18.0!!! NOT VERSION 1.20.3 OR WHATEVER THE LATEST IS!!!
    - "No HTTP Triggers found" Issue will arise otherwise!!
- Python 3.12
- Azure Storage Explorer

### Setup
1. Activate the virtual environment with `ctrl + shift + p` then `Python: Create Environment`.

2. Install dependencies with `pip install -r requirements.txt`.

3. Start azurite with `ctrl + shift + p` then `Azurite: Start`.

4. Open Azure Storage Explorer and expand Local Emulator > Blob Containers and create a new container named `images`.

5. Open the terminal in the root directory of the project and enter `func start`.

6. Upload an image to the images container and then visit `http://localhost:7071/api/results` in the browser (or query with the test-function.http file/other REST API tool) to see the results of the analysis.

7. Visit/query `http://localhost:7071/api/results/ID_HERE` with the ID to see your results!

### Cleanup

1. Open the terminal in the root directory of the project and press `ctrl + c`.

2. Terminate Azurite with `ctrl + shift + p` then `Azurite: Close` and `Azurite: Clean`.
