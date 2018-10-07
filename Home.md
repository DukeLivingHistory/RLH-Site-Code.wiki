Welcome to the RLH-Site-Code wiki!

**2018-10-07 Parsing Test:**

NOTE Chapter This is a chapter title

"C.R.E.A.M." is not a song by Doug E. Fresh...

This line tests to make sure colon: is not treated like a period.

This line tests to make sure semicolon; not treated like a period.

This line tests to make sure question marks are treated like a period?

This line tests to make sure exclamation marks are treated like a period!

The next line tests linking, and makes sure strong and block quote tags are ignored.

Salam was a theoretical physicist who won the Nobel Prize in Physics, along with Sheldon Glashow and Steven Weinberg, in 1979 for his contribution to the <a href="https://www.nobelprize.org/nobel_prizes/physics/laureates/1979/">electroweak theory</a>.
<blockquote><strong>ABDUS SALAM:</strong> Yeah, I invented that name and I tried to sell it to Weinberg. In ’78 conference in Tokyo, I said that electroweak is a good name, a simple name which will be easier. “No, let’s keep it electricity and magnetism unified with nuclear forces and so on.” He was not very partial to that but later on it simply caught on and the other names all died out.</blockquote>

The eight lines after this one should be ignored because they have  HTML tags – they shouldn't be eaten. This was a problem early on but was fixed and working just before the link fix.

This line tests to make sure<br>
Lines with HTML tags are left alone<br>

<ul>
<li>As idiot proof as possible 
<li>PC/Mac and Android/iPhone agnostic
<li>Used as much open source software as possible
<li>Didn’t preclude keeping existing habits
</ul>

Here’s the line right before the note chapter part 2 tag.

NOTE chapter Part 2:  2018-09-13 tests

This sentence ends with??

This sentence ends with FBI.

This sentence ends with a period and an ellipsis….

Text “Text” Text. This sentence has a middle initial: Jane C. Fairchild. 

The three following sentences should be parsed separately: 

“This is a short sentence in quotes.” “This is a short sentence in quotes.” “This is a short sentence in quotes.”

P1This text starts a new paragraph, so it should have a note tag above it. 

P2This text starts another new paragraph, so it should have a note tag above it. P2 continues the paragraph.

P3 starts a new paragraph – here’s some text that doesn’t end with a period, but because the next line starts with the name it should parse as a new segment anyway –

<v NAME> This sentence ends with a." 

<v NAME> This sentence ends with a." Here’s another line in the same paragraph. Here’s another line in the same paragraph. Here’s another line in the same paragraph.

<v NAME> This sentence ends with a?" Here’s another line in the same paragraph.

<v NAME> This sentence ends with a!" Here’s another line in the same paragraph.

Here’s another paragraph. Here’s another one in the same paragraph

Here’s another paragraph.

This text introduces a link: <a href="http://rlh.demo.sqnts.xyz/">http://rlh.demo.sqnts.xyz/</a>

Here’s more text.

Here’s how an image tag is treated: <img class="alignnone size-full wp-image-1546" src="http://livinghistory.sanford.duke.edu/wp-content/uploads/2016/09/image23-Guide-2017-05-05.png" alt="" width="1152" height="651" /> 

Here’s more text.

The following paragraph shows how a headings tag is treated. 

NOTE chapter <h2>Part 1: Journalism Cornerstone – and Roadblock</h2>

Here’s text after the headings tag.

Here’s the line right before the note chapter part 3 tag.

NOTE chapter Part 3:  Punctuation before speaker tests

Following is more punctuation before speaker tags…

<v NAME> This is a regular old sentence. 

Following is more punctuation….

<v NAME> This is a regular old sentence. 

Following is more punctuation–

<v NAME> This is a regular old sentence. 

Following is more punctuation—

<v NAME> This is a regular old sentence. 

Following is more punctuation  –

<v NAME> This is a regular old sentence. 

Following is more punctuation —

<v NAME> This is a regular old sentence. 

This is the second to last line.

This is the last line. 