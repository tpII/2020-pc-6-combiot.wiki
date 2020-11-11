A continuacion explicaremos la segunda alternativa para la decodificacion del codigo pdf417, haciendo uso de **Docker** y la libreria **pyzxing** (Python + Java) principalmente.

1) Instalamos docker en nuestras computadoras
2) Creamos el archivo Dockerfile con el siguiente contenido:
```
FROM python:3.8.6-alpine3.12
ENV VERSION=3.6.3
RUN apk add openjdk8 wget gcc g++ \
    && wget -O /tmp/maven.tar.gz https://apache.dattatec.com/maven/maven-3/3.6.3/binaries/apache-maven-$VERSION-bin.tar.gz \
    && tar -zxvf /tmp/maven.tar.gz -C /etc/ \
    && mv /etc/apache-maven-$VERSION /etc/maven \
    && pip install pyzxing
ENV PATH=/etc/maven/bin:$PATH
```
3) Creamos la imagen con el comando:
```
docker build -t combi .
```
4) Corremos la imagen de forma local:
```

```