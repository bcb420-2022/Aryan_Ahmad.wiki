## Objective
To setup foundations for the rest of the course - by setting up this wiki, getting started on journals, and installing Docker on our machine.

Estimated time: 1 hour

Actual time: 1 hour
 
## Procedure

### Setting up Github-related tasks

1. An issue was raised and invitations were received for allowed access to the repository
2. Wiki homepage was created using basic markdown
3. Links to my repo as well as this wiki were added to `Student_Wiki`
4. Journal entry 1 (this journal) was constantly updated during the Docker installation process as well as Course prep and R refreshers. 

### Setting up Docker

1. Docker was installed from the official website.
2. As per instructions in `R Basics` A new folder was made
3. BCB420 Base image was installed via the command

`docker run -e PASSWORD=changeit --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2022`


4. On a browser, `localhost:8787` was visited to confirm successful installation. 

## Results

A wiki was successfully set up and Docker was successfully installed! The container is able to load properly locally via `localhost:8787`

## Conclusions
## Next Steps

* Remember to always 
* We do not have to worry about ARM related hiccups that occur with M1 macs, as this is an Intel machine. Be careful to not accidentally use items intended for ARM use.
## References
