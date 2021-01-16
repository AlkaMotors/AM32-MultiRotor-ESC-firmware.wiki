## Open Esc Eeprom Format. 48 Bytes.
### Common Section First 18 Bytes

        0x01,              // esc boot byte, must be 1 in order to load main app byte 0
        0x00,              // eeprom version 0-255
        0x01,              // bootloader version 0-255
        0x01,              // firmware version major
        0x04,              // firmware version minor
        0x6e, 0x45, 0x73, 0x63, 0x56, 0x31, 0x2e, 0x32, 0x23, 0x20, 0x20, 0x20,   // ESC name, 12 bytes
        0x00,              // direction reversed byte 17 default 0
        
### Hardware Specific 30 Bytes

        0x00,      //bidirectional mode 1 for on 0 for off byte 18 default 0
        0x00,      //sinusoidal startup byte 19 default 0
        0x01,      //complementary pwm byte 20 default 1
        0x01,      //variable pwm frequency 21 default 1
        0x01,      //stuck rotor protection 22 default 1
        0x02,      // timing advance x7.5, ei 2 = 15 degrees byte 23 default (0x02)
        0x18,      // pwm frequency mutiples of 1k..  byte 24 default 24khz (0x18)
        0x64,      // startup power 50-150 percent default 100 percent byte 25 ( 0x64)
        0x37,      // motor KV in increments of 40 default 55 = 2200kv
        0x0e,      // motor poles default 14 byte 27
        0x01,      // brake on stop, default 1 byte 28
        0x00,      // stall protection, default 0, byte 29
        0x00,      // low voltage cutoff active default 0
        0x30,      // cell cuttoff voltage in volts * 10.. default 30 = 3.0v byte 31
	
        0x23, 0x20, 0x20, 0x20, 0x23,  // unused for now
        0x4e, 0x45, 0x4f, 0x45, 0x53, 0x43,  // unused
        0x23, 0x66, 0x30, 0x35, 0x31  // up to byte 48 for future use