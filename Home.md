## Welcome to the XKCDLand Game!
Based on xkcd #721, xkcd #256 and Flatland (http://www.gutenberg.org/files/201/201-h/201-h.htm)
Some influence of 'a dark room' cannot be denied either ;)

## Potential problems
If you get this error:
` File "/usr/lib/python2.7/dist-packages/PIL/Image.py", line 528, in __getattr__
    raise AttributeError(name)
AttributeError: __exit__
`
upgrade your version of PILLOW with
`pip install PILLOW --upgrade`

## Development anecdotes
### A in a boat
In Flatland, I did not find a reference how boats would work (or if there are such things as rivers, and oceans). The only mention of the sea in the book are 
 *  "your sailors have very similar experiences while they traverse your seas" - this is a comparison for 3D readers
 * "Saying these words, he leaped with great dexterity into the sea (if I may so call it) of Flatland, right in the midst of the ring of Counsellors." - this references the entirety of flatland as a surface.

So, how would A. Square travel through the seas? If there was such a thing as 'water', what would be a rowing boat, or a sailing boat? I am assuming, one of the properties of water is, that A. Square cannot be fully surrounded by it. At least we know, houses are protected against rain with north facing roofs, so the inhabitants of Flatland seem to mind it at least a little. So A. Square will have to be inside a closed environment. How will A. Square propel itself? For this I looked into the world of single-celled beings, Euglena (https://en.wikipedia.org/wiki/Euglena) and Paramecium (https://en.wikipedia.org/wiki/Paramecium). In the end I went with the multiple smaller Cilia of Paramecium, since that propulsion is not directional, thus simplifying the sprite for being in a boat ;)

I imagine that A. Square would wiggle inside the boat in a regular pattern, changing patterns to change the wiggling motion and thus to move one way or the other.

### Borders
There are around 200 borders...

### A. Square speaking on Rain
 * "...Moreover, the rain (which falls at stated intervals) coming always from the North..."
 * "... houses, which of course have their side-walls running for the most part North and South, so that the roofs may keep off the rain from the North ..."
 * "... the manner in which the rain originates in the intervals between our various zones, so that the northern regions do not intercept the moisture from falling on the southern..."
 * "... The pattering of the rain had long ago announced nightfall;..."

### Women and men and social hirarcy

We decided to leave the characters of Flatland gender neutral, getting rid of line women murdering with their butts and making them two dimensional as well. However, we are inconsistent and did not modernise the corners based hierarchical structure...

### Pygame

Writing a game in pygame was rather easy. Deploying it  - not so much.