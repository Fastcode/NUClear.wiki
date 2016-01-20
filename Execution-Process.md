## Initialisation Phase (single threaded)
 * Reactor's constructors are executed
 * Initialise scope reactions are executed
 * Startup reactions are executed

## Execution Phase (multi threaded)
 * Reactions run as normal via the thread pool

## Shutdown Phase
 * Shutdown event is executed
 * All non direct emits are silently dropped