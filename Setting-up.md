# Setting up RetroBoard

## On this page

* How to run RetroBoard in Docker
* How to run RetroBoard without Docker

## How to run RetroBoard in Docker

RetroBoard is designed to run in a Docker container, making the initial setup simpler than many other solutions. The only requirement is to provide a persistent directory for storing the database. This ensures that updates can be applied without the risk of losing any data.

To run RetroBoard, simply pull the container from the GitHub Container Registry. The exact image URL is listed under the Releases tab for each version.

It’s recommended to always upgrade to the latest release to benefit from the newest features. Don’t worry—your data will remain safe and intact across updates.

## How to run RetroBoard without Docker

While running RetroBoard in a container is the recommended approach, it is also possible to run it outside of Docker if needed. 

1. Clone the repository, then build the frontend to work with the backend by running the script:
```
./build_frontend.sh
```
2. Set up a Python virtual environment, which is the recommended method for managing dependencies:
```
python3 -m venv rb_venv
source rb_venv/bin/activate
```
3. Install the required Python dependencies using `pip`:
```
python3 -m pip install -r requirements.txt
```
4. Enter the directory `src` then start the application using Gunicorn:
```
gunicorn -w 1 -b 0.0.0.0:8000 run:app
```
The application will be available on port 8000.
