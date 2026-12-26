FROM hamelsmu/fastpages-nbdev@sha256:1e096f285fc31be51401a986301e8838db6ecad1643046e2d962e78fb3a817e2

WORKDIR /fastpages
COPY . .
RUN chmod u+x action_entrypoint.sh
RUN chmod u+x word2post.sh

CMD [ "/fastpages/action_entrypoint.sh" ]
