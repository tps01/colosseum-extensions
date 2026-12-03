Getting started
===============

``colosseum-extensions`` provides optional Colosseum extensions. Its
``colosseum_extensions.ui`` subpackage is the Qt desktop runner, distinct from
the ``colosseum-gui`` automation plugin (``col.gui.*``).

Requirements
------------

* Python 3.10 or newer
* ``colosseum-core`` 0.18.15 or newer in the 0.18 series, in the same virtual environment
* A display (or ``QT_QPA_PLATFORM=offscreen`` for headless smoke only)

Install
-------

From a GitHub Release wheel::

   python -m pip install "./colosseum_extensions-<version>-py3-none-any.whl"

Or for development, from a clone::

   python -m pip install -r requirements.txt

Launch
------

Any of these work after install::

   colosseum --gui
   colosseum-extensions
   python -m colosseum_extensions.ui

Core alone prints an installation diagnostic when ``--gui`` is used without
``colosseum-extensions``.

See :doc:`/config_reference` for saved settings and :doc:`offline_bundles` for disconnected installation.
