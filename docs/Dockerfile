FROM nginx@sha256:fcc9c3ed2bead1478188a20f03ce67b022d01c2958cb5f3ddf99e92960a88c04
WORKDIR /usr/share/nginx/html
# docker build is expected to be run with the root of the repository as the build context
COPY ./docs .
EXPOSE 80
