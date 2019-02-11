Welcome to the bosch-thermostat-http-client-python wiki!

## Climate component

| Function                                               | Implemented | Tested by dev | Tested | Notes                                                                                                                                       |
|--------------------------------------------------------|-------------|---------------|--------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Create climates components                             | YES         | YES           |        |                                                                                                                                             |
| Get temp for climate                                   | YES         | YES           |        |                                                                                                                                             |
| Set temperature   in auto mode                                     | YES         | NO            |        |                                                                                                                                             
| Set temperature in manual mode                                        | NO         | NO            |        |                                                                                                                                             |
| Set mode [auto manual]                                 | YES         | NO            |        |                                                                                                                                             |
| Set holiday mode                                       | NO          |               |        | how to do that, is not simple on/off in buderus. Has to create holiday somehow.                                                             |
| Add service to manually refresh scheme of Bosch device | NO          | NO            |        | should be for device or for entity or for both. Entity is easy. Device and both hard because need to delete entity and then lost history... |
| Calculate between C and F | NO          | NO            |        |  |