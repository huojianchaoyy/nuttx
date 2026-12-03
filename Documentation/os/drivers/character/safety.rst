==============
Safety Drivers
==============

The safety upper-half driver gives applications access to the safety
mechanisms of a chip: clock, power, CPU, flash, RAM, MPU and bus monitors,
temperature monitoring, error reporting, the safety management unit (SMU) and
register monitoring.  It is enabled with ``CONFIG_SAFETY``; its debug output is
selected with ``CONFIG_DEBUG_SAFETY`` and the ``_ERROR``, ``_WARN`` and ``_INFO``
options under it.

Lower-half drivers
==================

A lower-half driver implements ``struct safety_ops_s`` from
``include/nuttx/safety/safety.h`` and registers itself with:

.. c:function:: int safety_register(FAR struct safety_lowerhalf_s *lower, enum safety_module_e module, size_t result_size)

  Creates ``/dev/safety/<module>``, where ``<module>`` is one of ``clock``,
  ``power``, ``cpu``, ``flash``, ``ram``, ``mpu``, ``bus``, ``temperature``,
  ``error_report``, ``smu`` and ``reg``.  ``result_size`` is the size of the
  result data of the module.

At registration the upper half passes its handler to ``set_callback()``.  The
lower half calls the handler with an ``offset`` and a ``len`` to update part of
the result data, for example from its interrupt handler.  The upper half calls
``setup()`` when the device is opened for the first time and ``shutdown()``
when the last user closes it.

Application interface
=====================

``read()``
  Returns the latest result data.  The buffer must be exactly ``result_size``
  bytes long.  ``-EAGAIN`` is returned until the module reports its first
  result.

``poll()``
  ``POLLIN`` is reported while the file has a result it has not read yet: one
  that was reported before the file was opened, or an update since its last
  ``read()``.

``ioctl()``

  .. c:macro:: SAFETYIOC_INJECT

    Inject a fault.  The argument is passed to the ``inject()`` operation of
    the lower half.

  .. c:macro:: SAFETYIOC_SELFTEST

    Run the self-test of the module (``selftest()`` operation).  No argument.

  Other commands go to the optional ``ioctl()`` operation of the lower half.
