# EMT REST Service

A historical personal project from 2016 exploring public transport data integration in Valencia, Spain.

## Overview

A lightweight Python REST service that retrieves and parses HTML responses from the EMT Valencia website and exposes bus stop information and estimated arrival times as JSON.

## API

| Endpoint | Purpose |
| --- | --- |
| `GET /haltestelle/<haltestelle>/` | Search for bus stops by name. |
| `GET /bus/<haltestelle>/<bus>/` | Retrieve arrival information for a stop. |

The original implementation does not filter arrivals by the bus parameter.

## Technologies

Python, Flask, Requests and Beautiful Soup.

## Status

Preserved as a historical learning project. The original implementation is available on the [develop branch](https://github.com/jmpereztorres/emt-rest-service/tree/develop). It is not maintained, and compatibility with the current EMT website is not guaranteed.

This is an independent experiment, not an official EMT Valencia API.
