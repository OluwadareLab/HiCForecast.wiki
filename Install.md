HiCForecast is written in **Python 3.8.10** and utilize **GPU**. User can use `CLI` or `Docker` container to run HiCForecast. All the packages are listed below:
  
PIP Packages:
* scikit-learn==1.3.0
* scikit-image==0.21.0
* torch==2.0.1
* torchvision==0.15.2
* opencv-python==4.8.0.74
* lpips==0.1.4
* pytorch-msssim==1.0.0
* tensorboard==2.13.0
* rpy2==3.5.13
* cooler

# Pip installation
1. First clone the git repository
   ```
   git clone https://github.com/OluwadareLab/HiCForecast.git
   cd HiCForecast
   ```
2. Run the following command to install all the pip packages..
   ```
   pip install -r requirements.txt
   ``` 

### OR

# Docker
HiCForecast runs in a Docker-containerized environment. User do not need to install anything inside container. Our image is prebuild with all the necessary packages. To run HiCForecast in a docker container, follow these steps:
1. Pull the HiCForecast docker image from docker hub using the command:
   ```
   docker pull oluwadarelab/hicforecast:latest
   ```
2. Run the HiCForecast container and mount the present working directory to the container using 
   ```
   docker run --rm --gpus all -itd --name hicforecast -v ${PWD}:${PWD} oluwadarelab/hicforecast:latest
   ```
3. Enter into HiCForecast container using 
   ```
   docker exec -it hicforecast bash
   ```