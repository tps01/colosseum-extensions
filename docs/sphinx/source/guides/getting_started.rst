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

From a GitHub Release wheel (``<version>`` is the version number in the
filename)::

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

Using the window
----------------

Pick a test script or suite, choose config and metadata paths as needed, and
start a run. The window streams the log and links to the output folder under
``outputs/``.

**Stop** cancels the active run with result ``INCOMPLETE`` and skips pending
suite slots, including scripted teardown. A graceful stop saves that Incomplete
result. If the runner still has not exited after five seconds, the desktop
force-stops it and artifacts may be partial.

Saved path selections and environment overrides are documented in
:doc:`/config_reference`. Disconnected installs are in :doc:`offline_bundles`.
