### Interface `ISubject`

#### Methods

1. **`stanley_lib$removeObserver(PlayerTemperatureObserver observer)`**
   - **Description:** Removes a `PlayerTemperatureObserver` from the list of observers.
   - **Parameters:**
     - `observer` (`PlayerTemperatureObserver`) - The observer to remove.

2. **`stanley_lib$registerObserver(PlayerTemperatureObserver observer)`**
   - **Description:** Registers a `PlayerTemperatureObserver` to receive updates.
   - **Parameters:**
     - `observer` (`PlayerTemperatureObserver`) - The observer to register.

3. **`stanley_lib$notifyObservers()`**
   - **Description:** Notifies all registered observers of a change in state.

4. **`stanley_lib$getState()`**
   - **Description:** Gets the current state of player temperature (`PlayerTemperatureState`).
   - **Returns:** `PlayerTemperatureState` - The current state of player temperature.
