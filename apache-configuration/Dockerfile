FROM httpd:2.4-alpine

COPY httpd-docker.conf /usr/local/apache2/conf/extra/httpd-docker.conf

RUN sed -i \
      -e 's/^#\(LoadModule headers_module \)/\1/' \
      -e 's/^#\(LoadModule include_module \)/\1/' \
      -e 's/^#\(LoadModule proxy_module \)/\1/' \
      -e 's/^#\(LoadModule proxy_http_module \)/\1/' \
      -e 's/^#\(LoadModule filter_module \)/\1/' \
      /usr/local/apache2/conf/httpd.conf \
 && printf '\nServerName localhost\nInclude conf/extra/httpd-docker.conf\n' >> /usr/local/apache2/conf/httpd.conf

EXPOSE 80
