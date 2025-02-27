# Local testing and development

## Docker setup

To locally test and use the tool, clone this repository to your local machine. Also, install [Docker](https://www.docker.com/).

**Note:** Although it has become customary to name the primary Git
branch `main` rather than `master`, **do not do so for PL repos** as
the server will not be able to sync them.  The server will only sync
to the `master` branch.

Follow [these instructions](https://firas.moosvi.com/oer/opb_training/content/pl_docker/docker_course_dev.html) to set up the PrairieLearn system locally. However, whenever you see `prairielearn/prairielearn` replace it with `ucbcbt/ucb-prairielearn:latest`.  

Once the Docker image is installed, you can run PrairieLearn by opening docker and then running the following command. 
```docker run -it --rm -p 3000:3000         -v $PWD:/course         -v /var/run/docker.sock:/var/run/docker.sock         ucbcbt/ucb-prairielearn:latest```

Windows users may find it easier to run the command in [WSL](https://learn.microsoft.com/en-us/windows/wsl/install). If all goes well, you should be able to access the local PrairieLearn portal at [http://localhost:3000/](http://localhost:3000/).

## Using the local PL portal
Click "load from disk" to load the courses and elements from the repository. Example questions using the Environment Diagram element type are available in the Environment Diagrams: Environment Diagrams".

For more information about how to use PrairieLearn, please see the [instructor documentation](https://prairielearn.readthedocs.io/en/latest/instructor-guide/). 

# Hosting Your Prairielearn (PL) Course On the Internet

## PL is Free and Open-Source
The biggest barrier discouraging educators from trying new PrairieLearn tools is, of course, setting up PrairieLearn. It may comfort you to know that the process of setting up PrairieLearn for students is easy, and you can do it completely for free because PrairieLearn is 100% open source. PrairieLearn only has paid models for instructors who need to use PL's servers to host, have over 20 students, and have already used PL for free for one term. 

## If you have <= 20 students
You can run PrairieLearn on PL's own servers completely for free, with all the features PrairieLearn offers. Since you don't have to worry about hosting PL on your institution's servers, you can skip straight to [setting up your course](https://prairielearn.readthedocs.io/en/latest/instructor-guide/). 

## If you have > 20 students
You can [use PrairieLearn for free indefinitely by hosting it on your institution's servers](https://prairielearn.readthedocs.io/en/latest/running-in-production/setup/). Here is a [video guide on hosting PL](https://www.youtube.com/watch?v=gjVnW6Q-2BE). 

PL allows instructors to host PL completely for free for one term while you decide if you want to use it long term. After that initial term, if you do not have an institutional server or are unable to use one, [PL's servers can be used priced per student](https://www.prairielearn.com/pricing) at various pricing levels dependent on your needs. [For a free trial, contact PL here](https://www.prairielearn.com/contact).

