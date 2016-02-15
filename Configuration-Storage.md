All user-specific settings are stored in on-chip EEPROM

## EEPROM Pointers
Objects are referenced to each other within the EEPROM using pointers. The type: eeptr_t is a 16-bit byte offset from the EEPROM start address.

## Endianness
TBD. Conform to avr's endianness

## Packing
TBD. Conform to whatever avr-gcc's default struct packing behavior is.

# EEPROM Header
The header is always located at the start of the EEPROM address space.

Offset | Type     | Name      | Description
------ | -------- | --------- | ---
0      | uint32_t | timestamp | Copy of the firmware's timestamp that wrote the EEPROM contents
       |          |           | EEPROM settings are only loaded if this timestamp matches the firmware's