FROM alpine:3.24@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf AS plain

# /etc/at.allow of Alpine admits root alone; the at job of a user is part
# of the test. ssmtp is fetched, not installed: the test installs it to
# check the conflict over /usr/sbin/sendmail.
RUN apk add --no-cache at strace setpriv \
    && echo alice >> /etc/at.allow \
    && mkdir /opt/ssmtp \
    && cd /opt/ssmtp \
    && apk fetch -R ssmtp \
    && adduser -D alice \
    && adduser -D queuer
