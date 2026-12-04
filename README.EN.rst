==================
Open Archiefbeheer
==================

.. image:: https://raw.githubusercontent.com/maykinmedia/open-archiefbeheer/refs/heads/main/.github/assets/open-archiefbeheer-logo.svg
    :height: 100px
    :alt: Open Archiefbeheer

:Version: 2.2.0
:Source: https://github.com/maykinmedia/open-archiefbeheer
:Docker hub: https://hub.docker.com/r/maykinmedia/open-archiefbeheer
:Keywords: ``open-archiefbeheer archiveren zaken``
:PythonVersion: 3.12

|build-status| |code-quality| |ruff| |coverage| |python-versions| |docker| |docs|

Create, manage and execute destruction lists, for use with "Zaakgericht werken" (case-oriented working) (`Nederlandse versie`_).

Developed by `Maykin B.V.`_.


Introduction
============

Open Archiefbeheer (records management) gives you control over your data layer, allowing you to destroy data held in connected registries in accordance with statutory retention periods—fully in line with 'Common Ground' principles.

Open Archiefbeheer enables you to:

* Compile destruction lists
* Review destruction lists and exclude specific cases
* Assign various roles and co-reviewers
* Apply the 'four-eyes' principle (dual authorization), with the option for a streamlined procedure for specific case types
* Execute the actual destruction of records
* Access a complete audit trail
* Extend functionality to multiple registries via plugins
* Generate a certificate of destruction and save it as a new case

All of this is delivered through an intuitive user experience and a well-designed process that complies with laws and regulations—developed in collaboration with various records managers and archivists.


Sustainable Management
======================

This software is open source and free to use under the terms of the EUPL. However, safe and reliable use in a production environment requires structured management, including security updates, dependency and release management, quality assurance, and vulnerability handling. Maintaining public-facing functions associated with the open-source product also requires a sustained commitment.

**Public code calls for public responsibility.**

The `Stakeholders`_ expect public organizations, using this software in production, to make a financial contribution towards its collective maintenance.

Read more about the management organization, contributions, and responsibilities in `PROJECT_GOVERNANCE.md`_.


References
==========

- `Documentation <https://open-archiefbeheer.readthedocs.io/>`_
* `Docker image <https://hub.docker.com/r/maykinmedia/open-archiefbeheer>`_
* `Issues <https://github.com/maykinmedia/open-archiefbeheer/issues>`_
* `Code <https://github.com/maykinmedia/open-archiefbeheer>`_


Licence
=======

Copyright © de `Stakeholders`_, 2026

Licensed under the `EUPL`_.

.. _`Nederlandse versie`: README.NL.rst
.. _`Maykin B.V.`: https://www.maykin.nl
.. _`Stakeholders`: STAKEHOLDERS.md
.. _`PROJECT_GOVERNANCE.md`: PROJECT_GOVERNANCE.md
.. _`EUPL`: LICENSE.md

.. |build-status| image:: https://github.com/maykinmedia/open-archiefbeheer/actions/workflows/ci.yml/badge.svg
    :alt: Build status
    :target: https://github.com/maykinmedia/open-archiefbeheer/actions/workflows/ci.yml

.. |code-quality| image:: https://github.com/maykinmedia/open-archiefbeheer/actions/workflows/code_quality.yml/badge.svg
    :alt: Code quality checks
    :target: https://github.com/maykinmedia/open-archiefbeheer/actions/workflows/code_quality.yml

.. |ruff| image:: https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json
    :target: https://github.com/astral-sh/ruff
    :alt: Ruff

.. |coverage| image:: https://codecov.io/github/maykinmedia/open-archiefbeheer/branch/main/graphs/badge.svg?branch=main
    :alt: Coverage
    :target: https://codecov.io/gh/maykinmedia/open-archiefbeheer

.. |python-versions| image:: https://img.shields.io/badge/python-3.12-blue.svg
    :alt: Supported Python versions

.. |docker| image:: https://img.shields.io/docker/v/maykinmedia/open-archiefbeheer
    :alt: Docker image
    :target: https://hub.docker.com/r/maykinmedia/open-archiefbeheer/tags

.. |docs| image:: https://readthedocs.org/projects/open-archiefbeheer/badge/?version=latest
    :alt: Read the docs image
    :target: https://open-archiefbeheer.readthedocs.io/en/latest/
