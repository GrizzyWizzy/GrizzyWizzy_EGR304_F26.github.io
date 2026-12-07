This is code to show proof of communication to teammates by using my button to turn their LED on and off:

#include "mcc_generated_files/system/system.h"
#include "mcc_generated_files/dac/dac1.h"

#include <stdint.h>

void main(void)
{
    // Initialize peripherals
    SYSTEM_Initialize();
    while (1)
    {
        // Check pushbutton on RC4
        if (IO_RC4_GetValue() == 0)
        {
            // Turn LED ON
            IO_RC3_SetHigh();
  // Output analog voltage through RA2
            DAC1_SetOutput(128);
        }
        else
        {
            // Turn LED OFF
            IO_RC3_SetLow();

 // Output 0V through RA2
            DAC1_SetOutput(0);
        }
    }
}
