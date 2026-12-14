SBOM and Vulnerabilities
========================

The App SDK creates a Software Bill of Materials (SBOM) for the demo bundle and checks it for
known vulnerabilities. This chapter describes how to run both steps, what they produce and where
their limits are.

Legal background
----------------

The Cyber Resilience Act, Regulation (EU) 2024/2847, obliges manufacturers of products with
digital elements to draw up an SBOM. The SBOM of the App SDK follows the technical guideline
BSI TR-03183-2 v2.1.0. This guideline is voluntary and does not establish a presumption of
conformity with the regulation. It is the most concrete description of an SBOM for the
regulation at present.

Creating the SBOM and the vulnerability report
----------------------------------------------

Run all commands in the root folder of the App SDK. ``make sbom`` and ``make cve-report`` call the
Makefile of the demo bundle inside the build container, there is no need to change into the bundle
project. Both steps read the results of a previous build. Neither is part of ``make all``.

#. Build everything the next steps need, that is the toolchain, the apps and the demo bundle::

      make all

#. Create the total SBOM of the demo bundle::

      make sbom

#. Check the SBOM for vulnerabilities::

      make cve-report

``make sbom`` stops if there is no bundle yet. ``make cve-report`` stops if there is no SBOM yet.
``make cve-report`` downloads the vulnerability database and needs internet access.

Results
-------

Both targets write their results to ``artifacts/docs``:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - File
     - Content
   * - ``<bundle>-sbom.json``
     - Total SBOM of the bundle in CycloneDX JSON format. It merges the SBOMs of the apps with the
       SBOM of the core image.
   * - ``<bundle>-vulnerabilities.json``
     - Vulnerabilities of the app dependencies in the JSON format of Grype. ``make cve-report``
       also prints them as a table.

``<bundle>`` is the name of the bundle file without the extension ``.raucb``.

The vulnerabilities of the operating system come from the cve-check of Yocto. Only a core image
build with SBOM creates this list, which takes considerably longer than ``make core``::

   make core-sbom

The list is deployed next to the core image::

   ${TQEM_BASE_DEPLOY_PATH}/snapshots/emos/<em-build version>/sources/cve-list/em-image-core-<machine>.cve.json

``TQEM_BASE_DEPLOY_PATH`` defaults to ``~/workspace/tqem/deploy``. The em-build version is the
reference of ``yocto/em-build`` in ``projects.yaml``.

Adding your own app
-------------------

An app appears in the total SBOM if it deploys an SBOM file below ``doc/`` of its deploy folder.
``make sbom`` collects every file ending in ``bom.json`` there. The toolchain creates these files
for two kinds of apps:

* Go backends: the toolchain creates the SBOM of the Go modules during the app build. The app
  needs no further setup.
* Vue frontends: the frontend builds with ``config/vite.buildProd.js`` of
  ``@tq-systems/em-ui-core``. The plugin ``rollup-plugin-sbom`` must be a dev dependency of the
  frontend, see the README of ``em-ui-core``. If the plugin is missing, the build warns and
  deploys no frontend SBOM.

The app must also be part of the bundle, as described in :doc:`quickstart/getting_started`.

The SBOM names its creator, which BSI TR-03183-2 requires. The bundle Makefile sets these
variables, and ``make sbom`` stops without a contact:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Variable
     - Content
   * - ``TQEM_SBOM_CONTACT_EMAIL``
     - Address to report a vulnerability to
   * - ``TQEM_SBOM_MANUFACTURER``
     - Name of the manufacturer of the bundle
   * - ``TQEM_SBOM_MANUFACTURER_URL``
     - Website of the manufacturer

The demo bundle sets TQ-Systems as its manufacturer. A bundle based on the demo bundle must set
its own values.

Coverage and limits
-------------------

Grype checks the app dependencies, that is the npm packages and the Go modules. The cve-check
of Yocto covers the packages of the operating system, because it knows the patches applied to
them. Grype therefore leaves out components without a language specific package type, so the
operating system is not rated twice. The entries for the bundle, the apps and the core image are
no packages and are not checked.

Only apps built in the App SDK bring their SBOM along. Apps that the bundle takes from the
TQ-Systems package server have no SBOM in the App SDK and are listed as gaps, see below.

Every run updates the vulnerability database first. Its build date is part of the output.
``make cve-report`` stops if the database is older than five days. ``GRYPE_DB_MAX_ALLOWED_BUILT_AGE``
changes this limit. The Grype version is fixed in the toolchain image.

``make cve-report`` does not fail on a found vulnerability and applies no threshold. It does not
rate whether a vulnerability is exploitable in the product. This rating is up to the
manufacturer of the bundle.

Finding gaps in your SBOM
-------------------------

A missing app SBOM does not stop ``make sbom``. The app remains in the total SBOM without
components and the build log names it. The SBOM itself marks the gap twice:

* The property ``emos.apps_without_sbom`` lists the apps without SBOM.
* The ``compositions`` section states ``incomplete`` instead of ``complete``.

Components without a usable version can not be matched against the vulnerability database. Grype
reports nothing for them, which does not mean they are free of vulnerabilities.

Fields of BSI TR-03183-2
------------------------

The guideline the SBOM follows is named in the property ``emos.sbom_guideline``. ``make sbom``
reports the mandatory fields that no input provides. It does not invent values for them.

.. list-table::
   :header-rows: 1
   :widths: 35 15 50

   * - Field
     - Fulfilled
     - Source or reason
   * - Creator of the SBOM, timestamp, serial number
     - yes
     - The contact variables of the bundle and the merge itself
   * - Dependencies with completeness
     - yes
     - The merge, see the ``compositions`` section
   * - Version
     - partly
     - The input SBOMs. A component without a usable version in its input SBOM keeps it.
   * - Creator of a component
     - partly
     - Set for the bundle, the apps and the core image. The components below them have no
       source for it.
   * - Executable, archive, structured
     - partly
     - Set for the bundle, the apps and the core image. The input SBOMs do not say this for
       the components below them.
   * - Filename
     - partly
     - The name of the bundle file. The components below it have no source for it.
   * - Distribution licence
     - no
     - The guideline counts a concluded licence only. No input SBOM provides one.
   * - SHA-512 of the delivered file
     - no
     - No input SBOM provides it.
