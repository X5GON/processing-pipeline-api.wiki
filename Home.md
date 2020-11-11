This wiki contains various information about how to setup the Processing Pipeline service, what are the different components used to create the pipeline and how to create new components if none of the provided fits your needs.

The framework is enables to process documents and text by extracting the documents content,
annotating and translating the text, and validating the output.

The framework is developed in TypeScript, but can be easily used on NodeJS.

The service is based on the [qtopology](https://github.com/qminer/qtopology) module,
which is a distributed stream processing layer and is able to construct components
for adding them to the tool.

## Table of Contents

- [Bolts](./Component:-Bolts). The components that interact with the data.
- [Spouts](./Component:-Spouts). The components that retrieve the data from an external source.
- [Topologies](./Component:-Topologies). The configuration files that specify how the bolts and spouts interact.

## Prerequisites

- Create `.env` file in the `env` folder. See instructions described in this [wiki page](./.env).

- node.js v10.23.0 and npm 6.14.8 or higher

    To test that your node.js version is correct, run `node --version` and `npm --version`.

### Textract Dependencies

The pipeline uses a nodejs module called [textract](./pkgs/textract) which allows
text extraction of most of text files. For some file types additional libraries need to be installed:

- **PDF** extraction requires `pdftotext` be installed, [link](http://www.xpdfreader.com/download.html).
- **DOC** extraction requires `antiword` be installed, [link](http://www.winfield.demon.nl/), unless on OSX
    in which case textutil (installed by default) is used.

## Setup
To install the project run

```bash
npm install
```

## Build
To build the project code run

```bash
npm run build
```


# Acknowledgments

This work is developed by [AILab](http://ailab.ijs.si/) at [Jozef Stefan Institute](https://www.ijs.si/).

The work is supported by the [X5GON](https://www.x5gon.org/), a project that connects OER repositories and provides services to improve the educational process.
