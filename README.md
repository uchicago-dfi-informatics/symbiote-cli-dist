# Symbiote CLI Tool (Public Release Version)

The official distribution repo for the Symbiote CLI tool. This repo contains the distribution package for the tool, generated from the main source repo.

## Installation
`npm i -g github:uchicago-dfi-informatics/symbiote-cli-dist`

> Node version >= 21 required

The CLI can then be invoked using `$ symbiote --help`

## Setup
You need to obtain an API key from the Symbiote web app and authenticate using `symbiote login`

## Common Issues
1. If you get a `failed to fetch` error, check that you have the correct node version and that your remote is reachable (often need a VPN for institutional deployments).
