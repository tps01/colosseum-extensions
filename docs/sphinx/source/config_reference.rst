Config reference
================

The desktop runner uses per-user settings for selected paths, working directory,
appearance, and window layout. The working directory resolves relative paths
and determines the output history displayed by the app. The saved selections
load on reopening. A run starts only when requested.

A nonempty ``COLOSSEUM_BENCH_CONFIG`` or ``COLOSSEUM_METADATA_PATH`` overrides
the corresponding saved Config or Metadata selection. These are runner
paths. Bench keys and test settings belong to the applicable core or plugin
configuration reference.

Use ``QT_QPA_PLATFORM=offscreen`` for headless smoke tests. Normal desktop
operation needs a display. See :doc:`/guides/development` for test setup.
