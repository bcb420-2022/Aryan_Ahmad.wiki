# Objective
To setup foundations for the rest of the course - by setting up this wiki, getting started on journals, and installing Docker on our machine.

Estimated time: 1 hour

Actual time: 1 hour
 
# Procedure

### Setting up Wiki Related tasks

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

# Results

A wiki was successfully set up and Docker was successfully installed! The specified container is able to load properly locally via `localhost:8787`

# Conclusions

Wikis are essential for understanding and replicating in regular software development. This task also showed the versatility and ease of installation of docker. With containers like this, something as robust as Rstudio can be used and tested in many different places.

# Next Steps

Next, we must finish the rest of the R prep. This includes creating our first notebook within the RStudio container. 

# References


Isserlin, R. (2019). BCB420 - Computational System Biology. Github.Io. https://bcb420-2022.github.io/General_course_prep/

Steipe, B. (2020). R Basics. Github.Io. https://bcb420-2022.github.io/R_basics


