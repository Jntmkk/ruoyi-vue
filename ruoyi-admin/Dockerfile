FROM registry.cn-hangzhou.aliyuncs.com/dockerhub_mirror/java:17-anolis

WORKDIR /ruoyi

COPY target/ruoyi-admin.jar /ruoyi/ruoyi-admin.jar

EXPOSE 8080

CMD ["java", "-Djava.security.egd=file:/dev/./urandom", "-jar", "/ruoyi/ruoyi-admin.jar"]
