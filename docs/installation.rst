Installation
============

This guide covers installing **cfxdb** in your Python environment.

Requirements
------------

* Python 3.12 or later
* CPython (3.12 – 3.15)

.. note::

    cfxdb targets both CPython and PyPy in principle — its own code is pure
    Python — but PyPy is **temporarily unavailable**: cfxdb requires NumPy (every
    timestamp column is ``numpy.datetime64``), and no released NumPy currently
    ships a PyPy 3.12 wheel. PyPy support returns once NumPy ships PyPy wheels
    again. See :doc:`changelog` and
    `fleet#37 <https://github.com/crossbario/autobahn-crossbar-fleet/issues/37>`_.

Installing from PyPI
--------------------

The recommended way to install cfxdb is from PyPI:

.. code-block:: bash

    pip install cfxdb

This will install cfxdb and its dependencies including zLMDB.

Installing from Source
----------------------

To install the latest development version:

.. code-block:: bash

    git clone https://github.com/crossbario/cfxdb.git
    cd cfxdb
    pip install -e .

Verifying Installation
----------------------

Verify the installation by checking the version:

.. code-block:: python

    import cfxdb
    print(cfxdb.__version__)

Dependencies
------------

cfxdb depends on:

* **zLMDB**: Object-relational database layer for LMDB
* **NumPy**: ``numpy.datetime64`` is the type of every timestamp column in the
  cfxdb model classes, so NumPy is a required, import-time dependency
* **FlatBuffers**: Efficient serialization library
* **txaio**: Async networking compatibility layer
