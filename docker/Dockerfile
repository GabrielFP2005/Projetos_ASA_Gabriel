FROM debian
RUN apt update
RUN apt -y install nginx
COPY default.conf /etc/nginx/sites-enabled/default
WORKDIR /app
COPY index.html ./
EXPOSE 80
ENTRYPOINT ["nginx", "-g", "daemon off;"]
