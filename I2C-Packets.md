Here's a humidifier turn on

<img width="526" height="747" alt="image" src="https://github.com/user-attachments/assets/ce4e790d-a7f1-460a-aac5-916cd7f613b0" />

And a turn off

<img width="688" height="719" alt="image" src="https://github.com/user-attachments/assets/f2f8322a-b2c7-4b70-91fa-12810a739442" />

The system repeatedly reads 32 bit registers at 0x03, 0x07, 0x0B, 0x0F and 0x13 - my theory is that these are 5 capacitive sensors on the board. Even though we read 32 bits, the last two always appear to be zero

<img width="1783" height="743" alt="image" src="https://github.com/user-attachments/assets/6cd7ee8d-85e7-4874-8d20-8a2a7e511cac" />

There's also a 16 bit register at 0x01 - This usually returns 0x14 or 0x15 but it somethings goes up to 0x49 or 0x4b

<img width="781" height="723" alt="image" src="https://github.com/user-attachments/assets/02c99d71-64a2-42e9-ba1c-0fe4ea19d542" />
