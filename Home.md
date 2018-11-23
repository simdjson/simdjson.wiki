Welcome to the simdjson wiki!

bytecapacity is how many input bytes we can parse

structurals is made of  as many bytes as the (max) input, rounded up to a multiple of 64 bytes

Stage 1 populates structurals

structural_indexes is made of 32-bit values (up to one per input byte)

Stage 2 moves from structurals to structural_indexes


string_buf is the size of the document
number_buf is the size of the document * 4

So strings and numbers are written consecutively

I think that you write strings with the char '"' as a marker and the position of the string
on the tape, the strings are null terminated,

same conventions with floats and integers l (long int) d (double) as with strings, we write
the position on the data tape.

 ********* IDEA: since the string data is written consecutively on a tape, UTF-8 and 
unescaped values could be processed there *********

null, true, false gets written directly on the tape... (with zero padding to use 64-bits)

pj.write_tape(depth, 0, c); 


const u32 MAX_DEPTH = 256;
const u32 DEPTH_SAFETY_MARGIN = 32; // should be power-of-2 as we check this
                                    // with a modulo in our hot stage 3 loop
const u32 START_DEPTH = DEPTH_SAFETY_MARGIN;
const u32 REDLINE_DEPTH = MAX_DEPTH - DEPTH_SAFETY_MARGIN;
const size_t MAX_TAPE_ENTRIES = 127 * 1024;
const size_t MAX_TAPE = MAX_DEPTH * MAX_TAPE_ENTRIES;


I don't understand the MAX_TAPE_ENTRIES

The tape is made of 64-bit words.

tape_locs[depth]