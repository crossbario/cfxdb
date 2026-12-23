Changelog
=========

This document contains a reverse-chronological list of changes to cfxdb.

.. note::

    For detailed release information including artifacts,
    see :doc:`releases`.

26.12.1 (2026-12-23)
--------------------

**Other**

* **NumPy is now a direct, explicit dependency.** cfxdb has always required NumPy at import time — ``numpy.datetime64`` is the type of every timestamp column in the hand-written model classes, and several public model properties carry eager (def-level) ``np.datetime64`` annotations that evaluate on import — but it only declared NumPy *transitively* via ``zlmdb``. zLMDB made NumPy optional in 26.12.1 (crossbario/zlmdb#224), so cfxdb now declares ``numpy>=1.24.1`` in its own ``[project].dependencies`` to guarantee NumPy is installed. This only makes an existing requirement explicit; it changes nothing about current installs (#161)
* Runtime support moves to **Python 3.12+**: drop CPython 3.11, add **CPython 3.15**. ``requires-python`` is now ``>=3.12`` and the trove classifiers, ruff ``target-version``, the ``justfile`` environments (``ENVS``) and the CI test matrix build and test ``cpy312``/``cpy313``/``cpy314``/``cpy315``. The last cfxdb release supporting CPython 3.11 is the 26.11.x line. Part of the stack-wide Python 3.12 + CPython 3.15 propagation (crossbario/autobahn-crossbar-fleet#37; mirrors autobahn-python #1963 and zlmdb #221) (#161)
* **PyPy is temporarily unavailable.** cfxdb's own code is pure Python and PyPy-clean, but because cfxdb requires NumPy and no released NumPy ships a PyPy 3.12 (``pp80``) wheel — and, additionally, autobahn's cryptography floor (``>=51.0.1``) ships PyPy wheels for ``pp312`` only while NumPy ships them for ``pp311`` only, so no single PyPy has wheels for both — cfxdb has no viable PyPy build until those reconverge (expected ~NumPy 2.6/2.7 + PyPy 3.13). The blocker is purely wheel availability, not cfxdb or PyPy. The ``justfile`` ``_get-spec`` mapping keeps ``pypy312`` so ``just test pypy312`` can be run manually once NumPy ships PyPy wheels. Tracked in crossbario/autobahn-crossbar-fleet#37 (#161)
* Release 26.12.1: changelog, release notes and version (#164)

**Dependencies**

* Added ``numpy>=1.24.1`` as an explicit direct dependency. Previously inherited transitively via ``zlmdb``, which made NumPy optional in 26.12.1 (crossbario/zlmdb#224). Other floors unchanged: ``zlmdb>=26.6.1``, ``autobahn[all]>=26.6.1`` (#161)

26.11.1 (2026-11-30)
--------------------

**Other**

* ``just check-typing`` passes again with ty 0.0.98 and later: ty 0.0.97 renamed the rule ``unresolved-import`` to ``import-not-found``, and since 0.0.98 the old name in the ``--ignore`` list is reported as ``renamed-rule``, which failed the check (#145)
* Type-checking: fixed the 5 ``missing-union-attribute`` sites in ``src/cfxdb/`` and now enforce that ``ty`` rule in ``just check-typing`` instead of ignoring it (#149)
* ``just check-typing`` tracks ``ty``'s renamed diagnostic rule names so the typing gate keeps passing as the checker evolves, and reports a renamed rule as an error after the diagnostics it affects, so a silently-reactivated rule cannot pass unnoticed: ty 0.0.100's renames, plus — surfaced when the coordinated-release CI floated to ty 0.0.111 — ``call-non-callable`` → ``not-callable`` and ``invalid-return-type`` → ``invalid-explicit-return``; ty 0.0.111's new ``missing-module-member`` diagnostic (on dynamically-provided imports such as ``txaio.time_ns``) is ignored alongside the existing import/attribute rules (#148)
* Fleet: materialize ``python-package`` aspect membership and apply the shared WAMP fleet aspect rollouts — ``python-package`` (including house MIT headers and the generated-``__init__.py`` header revert; #125, #128, #131, #133, #136), Way-A (#142) and ``gh-actions`` (#154) — and bump the ``.cicd`` submodule to wamp-cicd ``4c2f9ac`` (#139)
* Adopt the contribution workflow shared by all WAMP projects: ``CONTRIBUTING.md``, the pull request template and ``.audit/README.md`` are deployed byte-identically from wamp-cicd (GitHub issue first, red → green tests, AI-assistance disclosure) and kept in sync by a CI drift check; project-specific notes moved to a new ``DEVELOPMENT.md``. ``.cicd`` and ``.ai`` are pinned to the same commits across the WAMP fleet, and the shared workflow recipes (``just where``, ``new-branch``, ``publish``, ``land``) are imported; the release meta-recipe ``publish`` is renamed ``publish-release`` (#121)

**Dependencies**

* Floors unchanged: ``zlmdb>=26.6.1``, ``autobahn[all]>=26.6.1``. The FlatBuffers schemas (cfxdb ↔ autobahn are a schema pair) did not change this cycle, so the pair floor does not need to move; crossbar pins the coordinated 26.11.1 floor for the group

26.6.1 (2026-06-18)
-------------------

**Dependencies**

* Require ``zlmdb >= 26.6.1`` and ``autobahn[all] >= 26.6.1`` for the coordinated WAMP 26.6.1 release (`#117 <https://github.com/crossbario/cfxdb/issues/117>`_)

**Build & CI/CD**

* Bump the shared ``wamp-ai`` (→ ``4669dc8``) and ``wamp-cicd`` (→ ``f77ca2b``) Git submodules to match the rest of the WAMP project group; the ``wamp-cicd`` bump carries the GHSA-6658 shell-injection hardening in the shared ``identifiers.yml`` reusable workflow (`#117 <https://github.com/crossbario/cfxdb/issues/117>`_)
* Converge the GitHub Discussions release announcement onto a single mechanism, matching autobahn-python / txaio: the ``release-post-comment.yml`` workflow now resolves the ``ci-cd`` Discussions category **by name** (case-insensitive) and posts for both nightly and stable releases, and the redundant ``softprops`` ``discussion_category_name`` was removed from the release steps so a release posts exactly one announcement (`#117 <https://github.com/crossbario/cfxdb/issues/117>`_, resolves `#114 <https://github.com/crossbario/cfxdb/issues/114>`_)

25.12.2 (2025-12-15)
--------------------

**New**

* Added ``generate-release-notes`` justfile recipe for documentation integration
* Added ``docs-integrate-github-release`` justfile recipe with chain-of-custody files
* Added ``.github/workflows/README.md`` documenting CI/CD architecture
* Added ``release-post-comment.yml`` workflow for GitHub Discussions notifications

**Fix**

* Fixed autoapi duplicate object warnings by adding suppress_warnings in conf.py (#82)
* Consolidated ``download-github-release`` recipe to use ``/tmp/release-artifacts/<tag>`` path
* Fixed release workflow to properly upload wheels (corrected check-release-fileset parameters)
* Fixed OpenSSL checksum format handling in download-github-release recipe
* Aligned download-github-release recipe with autobahn-python/zlmdb for consistency

**Other**

* Updated dependencies: autobahn[all]>=25.12.2, zlmdb>=25.12.2
* Removed tox from dev dependencies (no longer used)
* Added documentation for WHY both zlmdb and autobahn dependencies are needed (#112)

25.12.1 (2025-12-10)
--------------------

**New**

* Modernized build system: migrated from setup.py to pyproject.toml with hatch backend
* Added comprehensive just recipes for development workflow (create, install-dev, check, test, docs, dist)
* Added uv for fast Python environment management
* Added ruff for code formatting and linting (replaces flake8/black)
* Added ty (Astral) for type checking
* Added Sphinx documentation with MyST Markdown support and furo theme
* Added sphinx-autoapi for automatic API documentation generation
* Modernized CI/CD workflows with chain-of-custody verification using wamp-cicd reusable actions

**Fix**

* Fixed flatbuffers import: now uses zlmdb's vendored flatbuffers via ``from zlmdb import flatbuffers``
* Fixed import sorting (I001) errors across all source files
* Excluded generated code (``src/cfxdb/gen``) from ruff linting

**Other**

* Updated dependencies: autobahn>=25.12.1, zlmdb>=25.12.1
* Added Python 3.11, 3.12, 3.13, 3.14 support in CI
* Dropped Python 3.9, 3.10 support (minimum is now Python 3.11)

..
    Format for entries:

    vX.Y.Z (YYYY-MM-DD)
    -------------------

    **New**

    * Description of new feature (#issue)

    **Fix**

    * Description of bug fix (#issue)

    **Other**

    * Description of other changes (#issue)
