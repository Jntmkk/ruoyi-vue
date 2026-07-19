FROM registry.cn-hangzhou.aliyuncs.com/dockerhub_mirror/nginx:alpine

COPY dist /usr/share/nginx/html

RUN echo 'server { \
    listen 80; \
    location /prod-api/ { \
        proxy_pass http://ruoyi-admin:8080/; \
        proxy_set_header Host $host; \
        proxy_set_header X-Real-IP $remote_addr; \
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; \
    } \
    location / { \
        root /usr/share/nginx/html; \
        index index.html index.htm; \
        try_files $uri $uri/ /index.html; \
    } \
}' > /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
