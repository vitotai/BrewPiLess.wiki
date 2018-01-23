Three buttons are needed for Up, Down, and Set, which simulate the operation of rotary encoder, right turn, left turn, and push-down.

To enable buttons, set the option, `BREWPI_BUTTONS` to true by adding `-DBREWPI_BUTTONS=true`. Check the pin allocation in `Config.h`.

`
#define UpButtonPin NODEMCU_PIN_D3
#define DownButtonPin NODEMCU_PIN_D4
#define SetButtonPin NODEMCU_PIN_D7
`

You can change the pin allocation to your configuration. Just don't use D8, which is pulled low to enable normal booting.
