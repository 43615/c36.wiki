# Code36 Version 1.8 - Instruction Manual

This is the first ever public release of my Code36 project, Version 1.8. I believe it is now feature-complete and ready to be published.

In short, it's a troll encoding for human pen&paper messages featuring many obfuscation methods meant to throw off most potential decryption attempts.

Though seeming unnecessarily complicated, the "difficulty level" used is completely up to the encoder.

I hope that even if this system doesn't prove useful to you in some impossibly rare spy movie scenario, it will at least be an interesting read and/or cool gimmick to share with your friends.

Feel free to ask questions, share and improve.

### Backstory (not required reading)
At first, I wanted to create an extremely simple Latin script. The base idea was to use a square cell for each character, and for the characters to be composed of one or two angled lines coming out of the middle. There are 8 possible line positions (45° intervals), which creates 36 possible combinations in total (hence the name Code36). 36 is enough for the 26 letters of the alphabet + 10 digits, but I wanted to go bigger. I added two shift states (Shift and Alt), thus enabling most of the characters to have 3 different meanings (shift&alt layer is unused). The base character set was created and Code36 was born. The base characters haven't changed since Version 1.0.
I then shared the code with an equally nerdy friend and we continued development for a bit. He added the rotational diacritics and the round and square brackets, which he suggested to make inverted. At this point, the true trolling potential of this encoding started to become apparent. It just so happened that around this time, we held a cipher competition in our math class. Code36, even in this early version, was the only one that remained uncracked at the end.
Eventually, we had to part ways. I continued the development by myself for a little bit, adding the date code flag (@). I kinda forgot about the project until I looked through my stuff a couple of weeks ago. I became interested again and added the rest of the features you're going to learn about.

## Reference Sheets
I made a low-res custom font to serve as a concept, it's not meant to be pixelated. The script is intended for pen&paper.
### Base characters
![](http://lostpix.com/img/2019-08/06/es705hy3rluok3uwuafv5b5bw.png)
### Diacritics and special characters
![](http://lostpix.com/img/2019-08/06/nq1nvmy3odfw5cg2gpli473rn.png)

## How it works
(I'll refer to the base characters by their row and column, for example n=B5)
### General rules
* The reading direction is left-to-right, top-to-bottom
* All characters and their diacritics must fit within a square cell
* A whitespace is a simple middle dot ·
* Any character that doesn't make sense is ignored, but can still be used as an ID (see below)
* Characters marked as "deleted" are ignored for all purposes
* Tip: Because the special characters and flags are visually distinct from the normal characters, frequent usage of fakes marked as "deleted" in creative ways is recommended.
### Diacritics
* Can be placed anywhere on any character (within the square cell)
* Always handled first when decoding (resolve all diacritics before doing anything else)
* The rotational ones say that the rotation has already been apllied (A7+45°L is equivalent to B6). When decoding, simply reverse the direction.
* Multiple diacritics can be used on the same character, which will simply add their meanings together. Two deletes are equivalent to no deletes.
### Special characters
* Brackets are supposed to be mirrored by default to confuse decryption attempts. This can be changed with the bracket direction flags.
* The round brackets (parentheses) visually mirror their contents.
* The square brackets act as if every character inside them had a deletion diacritic.
* The plus sign works well in conjunction with the mirrored brackets. For example, "+abc[def]..." might seem like "def" has something special done to it, but it's actually "abc" that's marked as deleted.
* The plain text markers are designed to mark non-c36 characters as valid. The contents are completely isolated from influence by c36 characters.
* The Copy and Goto markers mark a stretch of characters or a point in the text for later use. They require a (fully parsed!) ID character to work. It needs to be next to the marker (outside either one for a pair of copy markers) and separated by whitespaces from the rest of the text (for example: "Space GotoMarker D2 Space" or "Space B7 CopyOpen [abc] CopyClose Space"). No character is also a valid ID.
* The EoT character makes all following text on the same medium invalid, but only if read as valid. Does not invalidate Gotos, which may be used to skip it.
### Special base characters
* The characters C9-D3 can be manually assigned using D5. If some of C9-D3 are included in the same space-separated block (similar to IDs), the rest of the characters in that block will be assigned to them (plain text can be used). Otherwise, the characters are assigned to C9-D3 in the order they appear.
* D4 is a zero-width joiner. It's useful to express characters like Ä/Æ (A[+]E) and ß (S[+]S). Interpretation is up to the decoder.
### Flags
* Flags can change the base character grid. During encoding, they're handled in the order on the reference sheet (reverse order and direction when decoding). @ will rotate the specified row (A-D) by the specified amount, while $ will rotate columns (1-9). Custom rotation works by including some characters of the row/column to be rotated in the same block (similar to IDs). For example, @ B4 B8 will rotate row B by two characters (which will turn Es to Gs when encoding).
* \# will swap two or more characters specified in the same block. If more than two are included, they will be rotated in the order they appear in in the character set.
* To encode a character, simply mentally move around the character table using the currently set flags in the order on the reference sheet.
* An agreed-upon code may also be used for the flags, which is indicated by a lack of arguments for the flags.
* Additionally, the @ flag may also be used with the current date. For this, the flag must be doubled (@@) and a date can be supplied on the medium (if not, the current date is used). The date is used in DD/MM(/YYYY) format and is applied to the rows of the character table in order from A-D. If a year is specified, it adds to the day and month in the same order.
* The curly brackets are used to isolate a stretch of text from all outside flags. Additional flags can be specified within the brackets, but will not carry over to the outside.