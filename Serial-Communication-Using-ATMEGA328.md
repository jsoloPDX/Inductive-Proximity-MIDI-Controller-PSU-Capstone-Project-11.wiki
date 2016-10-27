# Serial Communication with ATMEGA328
### Practicum Team 11 - Fall 2016 ###

## MIDI 1.0 Specifications
From Wiki (https://en.wikipedia.org/wiki/MIDI_1.0): 
"It consists physically of a one-way (simplex) digital current loop electrical connection sending asynchronous serial communication data at 31,250 bits per second. 8-N-1 format, i.e. one start bit (must be 0), eight data bits, no parity bit and one stop bit (must be 1), is used, so up to 3,125 bytes per second can be sent."

## Baud Rate Calculations
We need a Baud rate of 31250 bits per second in order to be compatible with the MIDI 1.0 specifications. 

According to section 24.3 of the ATMEGA328 data sheet, the following formula can be used to calculate the UBRRn value that is needed to enable that particular baud rate: 

UBRRn = f_osc/(16*baud) - 1. This formula is valid for Asynchronous Normal mode, which is what we want. f_osc is our Atmega328 clock speed, which is 16MHz. 

Therefore, our UBRRn value will be: UBRRN = (16 * 10^6)/(16 * 31250) - 1 = 31.  

## Baud Rate Error Rate
According to section 24.11 of the data sheet, the error rate percent can be calculated from the following: 
ErrorPercent = [(BaudRateClosestMatch/BaudRate) - 1]^2 * 100. 
In our cause, our Calculated Baud rate was exact (it was an integer with no remainder). This means that our error percent will be equal to 0%, which is ideal. 

## Setting the Baud Rate in C Code
Please note, that much of this code is taken directly from or is a modified version of the example code found in the ATMEGA328 Data sheet. 

Also, the first time I use certain C operations or methods, I may go in considerable depth explaining them. Subsequent times, the explanations will be shorter. 

The following define statements calculate the UBRRn (MYUBRR) value, which is later used in the program: 

```c
#define FOSC 16000000 // Clock Speed
#define BAUD 31250
#define MYUBRR FOSC/16/BAUD-1
```

These two lines store the potentially 12-bit value of UBRRn (ubrr) into the UBRR0H and UBRR0L registers: 
```c
UBRR0H = (unsigned char)(ubrr>>8);
UBRR0L = (unsigned char)ubrr;
```

According to the data sheet: "UBRR0H contains the 4 most significant bits of the baud rate. UBRR0L contains the 8 least significant bits."

In our example, UBBRn = 31. 

An unsigned int is 32-bits in length, but assuming the math was done correctly, the most significant 20 bits should be zeros. Therefore our 12 most significant ubrr bits: 

``b11 b10 b09 b08 | b07 b06 b05 b04 b03 b02 b01 b00``  
``. 0 . 0 . 0 . 0 .| .0 . 0 . 0 . 1 . 1 . 1 . 1 . 1``  
   
So the first line: 
```c
UBRR0H = (unsigned char)(ubrr>>8);
```
shifts the values in ubrr to the right 8 bit positions and then casts the value as an unsigned char (8-bit) and stores into the UBRR0H register (8-bit). The values that are shifted "onto" the variable from the left are automatically zeros. The data that gets shifted "off" of the variable on the right are discarded.
  
So after shifting we have:  
``new bit position:  b11 b10 b09 b08 | b07 b06 b05 b04 b03 b02 b01 b00``  
``new bit position:  ................................. b11 b10 b09 b08``  
``new bit values: . . 0 . 0 . 0 . 0 .| .0 . 0 . 0 . 0 . 0 . 0 . 0 . 0``  
    

After casting, only the bits b07-b00 are stored into UBRR0H. 

In the second line: 
```c
UBRR0L = (unsigned char)ubrr;
```
the original bits (b07-b00) are stored into UBRR0L. The casting part: ``` (unsigned char)``` will cut off b08 and greater. 

## Enable Serial TX (and possibly RX)
According to 24.12.3 of the data sheet, the RXEN0 (bit 4) and TXEN0 (bit 3) bits of the UCSR0B register control whether TX and RX are enabled or disabled. A value of '1' will enable this mode, while a '0' will disable it. 

## Enable Serial TX in C code
The following line is all that is needed: 
```c
UCSR0B = (1<<TXEN0);
```
Similar to the previous section, the (1<<TXEN0) operation takes a 0b00000001, and shifts it right by three bits (TXEN0 = 3). Then it stores it into the UCSR0B register to enable TX. 

## Configure Additional Serial Settings
The UCSR0C register controls the following settings: 
Mode of Operation (We need Asynchronous)
Parity Mode (We need it Disabled)
Stop Bit (We need it to be 1)
Character Size (We need 8-bit)

Asynchronous is set by default, so we can leave those bits as they are. 
Parity mode is off by default, so we can leave those bits as they are. 
Stop bit is 1-bit by default, so we'll leave those bits as they are. 
Character size needs to be 8-bit, which isn't default. UCSZ0 needs three bits written to it to enable 8-bit: 011 (3 in decimal). 

## Configure Additional Serial Settings in C code
```c
UCSR0C = (3<<UCSZ00);
```

This line writes bits 011 in UCSZ02-UCSZ00 registers. 

## Serial Initialization - Bare-bones C Source Code
```c
#define F_CPU 16000000UL 
#define BAUD 31250
#define MYUBRR F_CPU/16/BAUD-1

#include <avr/io.h> 

void USART_Init( unsigned int ubrr);

void main( void )
{
	USART_Init(MYUBRR);

}

void USART_Init( unsigned int ubrr)
{
	/*Set baud rate */
	/* UBRR0H contains the 4 most significant bits of the
	baud rate. UBRR0L contains the 8 least significant
	bits.*/  
	UBRR0H = (unsigned char)(ubrr>>8);
	UBRR0L = (unsigned char)ubrr;
	

	/*Enable transmitter */
	UCSR0B = (1<<TXEN0);
	
	/* Set frame format: 8data */
	UCSR0C = (1<<USBS0)|(3<<UCSZ00);
}
```
## Basic AVR-GCC Compiler Commands
*This will likely be moved to a different spot in the WIKI, but I will include it here for now without any additional explanation.*  
  
The following commands were used to compile this "test.c" sample program:   
```bash
avr-gcc -g -Os -mmcu=atmega328 -c test.c
avr-gcc -g -mmcu=atmega328 -o test.elf test.o
avr-objcopy -j .text -j .data -O ihex test.elf test.hex
```

## Serial Transmission
With USART configured, and TX enabled, serial data transmission is almost ready.  

According to the ATMEGA328 data sheet: "The transmit buffer can only be written when the UDRE0 Flag in the UCSR0A Register is set. Data written to UDR0 when the UDRE0 Flag is not set, will be ignored by the USART Transmitter. When data is written to the transmit buffer, and the Transmitter is enabled, the Transmitter will load the data into the
Transmit Shift Register when the Shift Register is empty. Then the data will be serially transmitted on the
TxD0 pin."

This means that UDRE0 MUST be set to a value of 1, in order to successfully send a new character to the transmit buffer. Afterwards, 8-bits of data can be written by writing to the UDR0 register. 

## Serial Transmission - C code example
The following code was taken from section 24.7.1 of the Atmega328 Data sheet. UDRE was changed to UDRE0 in this included source code, because there are multiple serial ports available in the Atmega328.  

```c
void USART_Transmit( unsigned char data )
{
	/* Wait for empty transmit buffer */
	while ( !( UCSR0A & (1<<UDRE0)) );
	
	/* Put data into buffer, sends the data */
	UDR0 = data;
}
```  

The while loop reads the UCSR0A register, which contains the UDRE flag. The following is read, where 'x' means we don't care about this value: 0bxx?xxxxx. The part: (1<<UDRE0), creates a byte with a '1' in the UDRE0 position. In otherwords, you get: 0b00100000. When you AND these together, as is done in the condition statement for the while loop, all that is returned is the following: 0b00?00000, where the question mark can be equal to 0 or 1. If it is equal to 1, then the buffer is empty, and since !(1) = 0, the while loop finishes and data is sent. If the question mark is equal to 0, then the buffer is full, and since !(0) = 1, the while loop continues, and no new data is yet written.
  
The UDR0 = data; line, takes the unsigned char "data" and writes the value to UDR0, which is the transmit buffer.   

## Serial Initialization and Transmission - C sample code
The following code was compiled and tested on an Atmega328, that was connected to a serial terminal using a USB->Serial adapter board. The baud rate was temporarily changed in the source code, because the terminal emulator being used could not support 31250.   

```c  
#define F_CPU 16000000UL 

/*Serial Terminal application used for testing does not allow 
31250 baud, so changed temporarily for testing purposes.
Will change back when MIDI device becomes available.
#define BAUD 31250  */

#define BAUD 38400
#define MYUBRR F_CPU/16/BAUD-1

#include <avr/io.h> 
#include <util/delay.h>

void USART_Init( unsigned int ubrr);
void USART_Transmit( unsigned char data );

void main( void )
{
	USART_Init(MYUBRR);

	while(1)
	{
		// Chose an arbitrary character to test. 	
		USART_Transmit('C');
		_delay_ms(1000);
	}

}

void USART_Init( unsigned int ubrr)
{
	/*Set baud rate */
	/* UBRR0H contains the 4 most significant bits of the
	baud rate. UBRR0L contains the 8 least significant
	bits.*/  
	UBRR0H = (unsigned char)(ubrr>>8);
	UBRR0L = (unsigned char)ubrr;
	

	/*Enable transmitter */
	UCSR0B = (1<<TXEN0);
	
	/* Set frame format: 8data */
	UCSR0C = (1<<USBS0)|(3<<UCSZ00);
}

void USART_Transmit( unsigned char data )
{
	/* Wait for empty transmit buffer */
	while ( !( UCSR0A & (1<<UDRE0)) );
	
	/* Put data into buffer, sends the data */
	UDR0 = data;
}
```

## Basic MIDI Example
The MIDI Data format will be explained elsewhere, but the basic info is here:  https://www.midi.org/specifications/item/table-1-summary-of-midi-message
  
```c
#define F_CPU 16000000UL 
#define BAUD 31250
#define MYUBRR F_CPU/16/BAUD-1

#include <avr/io.h> 
#include <util/delay.h>

void USART_Init( unsigned int ubrr);
void USART_Transmit( unsigned char data );

void main( void )
{
	USART_Init(MYUBRR);
	unsigned char NoteON = 0x90;
	unsigned char DataNote = 0x30;
	unsigned char DataVelocity = 0x7F; 
	unsigned char NoteOFF = 0x80; 

	while(1)
	{
		// Test MIDI TX with some Note On/Off commands
		USART_Transmit(NoteON); 
		USART_Transmit(DataNote);
		USART_Transmit(DataVelocity);
		_delay_ms(1000);
		USART_Transmit(NoteOFF);
		USART_Transmit(DataNote);
		USART_Transmit(DataVelocity);
		_delay_ms(1000);
		
	}

}

void USART_Init( unsigned int ubrr)
{
	/*Set baud rate */
	/* UBRR0H contains the 4 most significant bits of the
	baud rate. UBRR0L contains the 8 least significant
	bits.*/  
	UBRR0H = (unsigned char)(ubrr>>8);
	UBRR0L = (unsigned char)ubrr;
	

	/*Enable transmitter */
	UCSR0B = (1<<TXEN0);
	
	/* Set frame format: 8data */
	UCSR0C = (1<<USBS0)|(3<<UCSZ00);
}

void USART_Transmit( unsigned char data )
{
	/* Wait for empty transmit buffer */
	while ( !( UCSR0A & (1<<UDRE0)) );
	
	/* Put data into buffer, sends the data */
	UDR0 = data;
}
```