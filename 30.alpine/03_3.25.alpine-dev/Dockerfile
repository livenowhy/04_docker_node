FROM crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/node:lts-alpine3.25
LABEL description="添加启动脚本"

EXPOSE 3000

RUN mkdir /share
WORKDIR /share

ADD run-server.sh /share/run-server.sh
RUN chmod +x /share/run-server.sh
CMD ["/share/run-server.sh"]

# notes: 该镜像是公开镜像-不得存放任何敏感信息
# crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/node:lts-alpine3.25-dev