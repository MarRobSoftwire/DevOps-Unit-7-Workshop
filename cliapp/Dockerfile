FROM ubuntu:xenial

# The data folder should be shared with the webapp
ENV DATA_FOLDER=/opt/chimera/data
WORKDIR /opt/chimera/bin

RUN apt-get update
RUN apt-get install -y jq curl cron

RUN touch /var/log/cron.log
COPY ./crontab ./crontab
RUN crontab crontab

COPY ./run.sh ./run.sh
RUN chmod +x ./run.sh

RUN curl --fail https://devops-cli-workshop.s3.eu-west-2.amazonaws.com/cliapp --output cliapp
RUN chmod +x cliapp

ENTRYPOINT printenv >> /etc/environment && cron -f && tail -f /var/log/cron.log
