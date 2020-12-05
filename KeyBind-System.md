## KeyBind System
Synapse has a System which can find out which button a Player did press by binding the buttons to commands.
So for Example when you want to say Synapse you pressed `i` your client have to send the command .keypress send 105.
In order to achieve it that the client does it on its own they are 3 Ways which each player must do.
`Note: It is not necessary because most plugins does an alternative to the keypress like an command but that costs more time in game`

## KeyPressInjector
1. Download the KeyPressInjector.exe [here](https://github.com/SynapseSL/Synapse/releases)
2. Execute the File
3. You are done and can start the Game!

## Editing ClientFiles
1. Open the Windows search and search `%appdata%`.
2. Go into the Folder called `SCP Secret Laboratory`.
3. Open the file `cmdbinding.txt`.
4. Remove all Lines.
5. Copy this Text into the file:
```
0:.keypress send 0
8:.keypress send 8
9:.keypress send 9
12:.keypress send 12
13:.keypress send 13
19:.keypress send 19
27:.keypress send 27
32:.keypress send 32
33:.keypress send 33
34:.keypress send 34
35:.keypress send 35
36:.keypress send 36
37:.keypress send 37
38:.keypress send 38
39:.keypress send 39
40:.keypress send 40
41:.keypress send 41
42:.keypress send 42
43:.keypress send 43
44:.keypress send 44
45:.keypress send 45
46:.keypress send 46
47:.keypress send 47
48:.keypress send 48
49:.keypress send 49
50:.keypress send 50
51:.keypress send 51
52:.keypress send 52
53:.keypress send 53
54:.keypress send 54
55:.keypress send 55
56:.keypress send 56
57:.keypress send 57
58:.keypress send 58
59:.keypress send 59
60:.keypress send 60
61:.keypress send 61
62:.keypress send 62
63:.keypress send 63
64:.keypress send 64
91:.keypress send 91
92:.keypress send 92
93:.keypress send 93
94:.keypress send 94
95:.keypress send 95
96:.keypress send 96
97:.keypress send 97
98:.keypress send 98
99:.keypress send 99
100:.keypress send 100
101:.keypress send 101
102:.keypress send 102
103:.keypress send 103
104:.keypress send 104
105:.keypress send 105
106:.keypress send 106
107:.keypress send 107
108:.keypress send 108
109:.keypress send 109
110:.keypress send 110
111:.keypress send 111
112:.keypress send 112
113:.keypress send 113
114:.keypress send 114
115:.keypress send 115
116:.keypress send 116
117:.keypress send 117
118:.keypress send 118
119:.keypress send 119
120:.keypress send 120
121:.keypress send 121
122:.keypress send 122
123:.keypress send 123
124:.keypress send 124
125:.keypress send 125
126:.keypress send 126
127:.keypress send 127
256:.keypress send 256
257:.keypress send 257
258:.keypress send 258
259:.keypress send 259
260:.keypress send 260
261:.keypress send 261
262:.keypress send 262
263:.keypress send 263
264:.keypress send 264
265:.keypress send 265
266:.keypress send 266
267:.keypress send 267
268:.keypress send 268
269:.keypress send 269
270:.keypress send 270
271:.keypress send 271
272:.keypress send 272
273:.keypress send 273
274:.keypress send 274
275:.keypress send 275
276:.keypress send 276
277:.keypress send 277
278:.keypress send 278
279:.keypress send 279
280:.keypress send 280
281:.keypress send 281
282:.keypress send 282
283:.keypress send 283
284:.keypress send 284
285:.keypress send 285
286:.keypress send 286
287:.keypress send 287
288:.keypress send 288
289:.keypress send 289
290:.keypress send 290
291:.keypress send 291
292:.keypress send 292
293:.keypress send 293
294:.keypress send 294
295:.keypress send 295
296:.keypress send 296
300:.keypress send 300
301:.keypress send 301
302:.keypress send 302
303:.keypress send 303
304:.keypress send 304
305:.keypress send 305
306:.keypress send 306
307:.keypress send 307
308:.keypress send 308
309:.keypress send 309
310:.keypress send 310
```
6. Starts the Game and Have fun

## Create Binds from Synapse
1. Open Steam
2. Right Click on SCP:SL
3. Click on Properties
4. Click on SET LAUNCH OPTIONS
5. type `-allow-syncbind` in the filed.
6. Click on OK
7. Start SCP:SL
8. Join any Synapse Server
9. Type `synccmd` 2 times in your Console
10. Type `.keypress sync` in your Console.
11. Type again `synccmd` in your Console.
12. You´re done and can now have Fun with it!