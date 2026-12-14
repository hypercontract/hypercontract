FROM nginx@sha256:de707b1306d43065f013aa76e07e2730dc380dd813e45cfd4d36a3cd54fc195d
WORKDIR /usr/share/nginx/html
# docker build is expected to be run with the root of the repository as the build context
COPY ./docs .
EXPOSE 80
