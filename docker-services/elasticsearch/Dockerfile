ARG ELASTIC_VERSION=8.15.0
FROM docker.elastic.co/elasticsearch/elasticsearch:${ELASTIC_VERSION}

# Install ICU analysis plugin for better multilingual text analysis
RUN elasticsearch-plugin install --batch analysis-icu
