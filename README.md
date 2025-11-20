# Getting started

This repository is a sample application for users following the getting started guide at https://docs.docker.com/get-started/.

The application is based on the application from the getting started tutorial at https://github.com/docker/getting-started

# Key Lessons Learned
- I have gained knowledge on how to containerize an application with Docker file by building an image, and running it as a container.
- I was also able to learn how to update the application by making changes to the app, rebuilding the image, and redeploying the updated container.
- On the third step, I learned how to share and publish images to Docker Hub by creating a repository and pushing my builds so they can be accessed or pulled from other environments like KodeKloud.
- I also explored how to persist the database by learning how volumes work and how they keep data safe even when containers stop or get removed.
- Next, was the usage of bind mounts. They were helpful because they showed how my local files can stay in sync with a container, making development faster and easier.
- I also learned how multiple containers can work together using a custom Docker network, such as linking an application container with a database container.
- I also learned the usefullness of Docker Compose, how it allowed multiple containers to be managed together through one configuration file., with a single command.
- The workshop also introduced image optimization techniques, like understanding how layers work, using build caching, and creating cleaner production images through multi-stage builds.
