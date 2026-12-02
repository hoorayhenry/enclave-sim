FROM busybox:1.36
ARG VERSION=dev
RUN mkdir -p /www && echo "enclave-sim worker ${VERSION}" > /www/index.html
EXPOSE 8080
CMD ["httpd", "-f", "-p", "8080", "-h", "/www"]
