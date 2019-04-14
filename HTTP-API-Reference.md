# Introduction

Default URL: http://localhost:7439/

# Endpoints

| Endpoint | Method | Description | Response |
| -------- | ------ | ----------- | -------- |
| ``/`` | ``GET`` | API Reference | Textual representation of an Erlang term |
| ``/metrics`` | ``GET`` | Prometheus Metrics Exporter | Prometheus |
| ``/api/requests`` | ``POST`` | Send requests written with the Graphbase DSL through the request's body | Textual representation of an Erlang term |

**NB: JSON serialization is not yet implemented !**

# Authentication

| Header Name | Description |
| ----------- | ----------- |
| REMOTE_USER | Name of an existing user that has been authenticated by an external service |
