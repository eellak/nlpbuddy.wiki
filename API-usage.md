## API usage

At the moment there's just a single API endpoint that expects some text and returns results of the analysis in json format. 

This URL is http://URL/api/analyze

Example:

```
user@user~$ curl -H "Content-Type: application/json" -XPOST --data '{"text": "Indonesia earthquake: 14 dead on tourist island of Lombok.A powerful earthquake has struck a popular tourist destination in Indonesia, killing at least 14 people."}' https://nlp.wordgames.gr:8000/api/analyze

```

Response

```
{"summary": "", "sentences": ["Indonesia earthquake: 14 dead on tourist island of Lombok.", "A powerful earthquake has struck a popular tourist destination in Indonesia, killing at least 14 people."], "named_entities": {"organization": ["Lombok"], "person": [], "location": ["Indonesia"]}, "text": "<span class=\"tooltip\" data-content=\"POS: PROPN<br> LEMMA: indonesia<br> DEP: compound\" style=\"color: red;\" >Indonesia </span><span class=\"tooltip\" data-content=\"POS: NOUN<br> LEMMA: earthquake<br> DEP: dep\" >earthquake </span><span class=\"tooltip\" data-content=\"POS: PUNCT<br> LEMMA: :<br> DEP: punct\" >: </span><span class=\"tooltip\" data-content=\"POS: NUM<br> LEMMA: 14<br> DEP: nummod\" style=\"color: red;\" >14 </span><span class=\"tooltip\" data-content=\"POS: ADJ<br> LEMMA: dead<br> DEP: ROOT\" >dead </span><span class=\"tooltip\" data-content=\"POS: ADP<br> LEMMA: on<br> DEP: prep\" >on </span><span class=\"tooltip\" data-content=\"POS: NOUN<br> LEMMA: tourist<br> DEP: compound\" >tourist </span><span class=\"tooltip\" data-content=\"POS: NOUN<br> LEMMA: island<br> DEP: pobj\" >island </span><span class=\"tooltip\" data-content=\"POS: ADP<br> LEMMA: of<br> DEP: prep\" >of </span><span class=\"tooltip\" data-content=\"POS: PROPN<br> LEMMA: lombok<br> DEP: pobj\" style=\"color: red;\" >Lombok </span><span class=\"tooltip\" data-content=\"POS: PUNCT<br> LEMMA: .<br> DEP: punct\" >. </span><span class=\"tooltip\" data-content=\"POS: DET<br> LEMMA: a<br> DEP: det\" >A </span><span class=\"tooltip\" data-content=\"POS: ADJ<br> LEMMA: powerful<br> DEP: amod\" >powerful </span><span class=\"tooltip\" data-content=\"POS: NOUN<br> LEMMA: earthquake<br> DEP: nsubj\" >earthquake </span><span class=\"tooltip\" data-content=\"POS: VERB<br> LEMMA: have<br> DEP: aux\" >has </span><span class=\"tooltip\" data-content=\"POS: VERB<br> LEMMA: strike<br> DEP: ROOT\" >struck </span><span class=\"tooltip\" data-content=\"POS: DET<br> LEMMA: a<br> DEP: det\" >a </span><span class=\"tooltip\" data-content=\"POS: ADJ<br> LEMMA: popular<br> DEP: amod\" >popular </span><span class=\"tooltip\" data-content=\"POS: NOUN<br> LEMMA: tourist<br> DEP: compound\" >tourist </span><span class=\"tooltip\" data-content=\"POS: NOUN<br> LEMMA: destination<br> DEP: dobj\" >destination </span><span class=\"tooltip\" data-content=\"POS: ADP<br> LEMMA: in<br> DEP: prep\" >in </span><span class=\"tooltip\" data-content=\"POS: PROPN<br> LEMMA: indonesia<br> DEP: pobj\" style=\"color: red;\" >Indonesia </span><span class=\"tooltip\" data-content=\"POS: PUNCT<br> LEMMA: ,<br> DEP: punct\" >, </span><span class=\"tooltip\" data-content=\"POS: VERB<br> LEMMA: kill<br> DEP: advcl\" >killing </span><span class=\"tooltip\" data-content=\"POS: ADV<br> LEMMA: at<br> DEP: advmod\" style=\"color: red;\" >at </span><span class=\"tooltip\" data-content=\"POS: ADV<br> LEMMA: least<br> DEP: advmod\" style=\"color: red;\" >least </span><span class=\"tooltip\" data-content=\"POS: NUM<br> LEMMA: 14<br> DEP: nummod\" style=\"color: red;\" >14 </span><span class=\"tooltip\" data-content=\"POS: NOUN<br> LEMMA: people<br> DEP: dobj\" >people </span><span class=\"tooltip\" data-content=\"POS: PUNCT<br> LEMMA: .<br> DEP: punct\" >. </span>", "keywords": "earthquake, indonesia, tourist, popular, lombok, strike, powerful, people, island, kill", "part_of_speech": {"adjectives": ["dead", "powerful", "popular"], "nouns": ["earthquake", "tourist", "island", "destination", "people"], "verbs": ["has", "struck", "killing"]}, "text_tokenized": ["Indonesia", "earthquake", ":", "14", "dead", "on", "tourist", "island", "of", "Lombok", ".", "A", "powerful", "earthquake", "has", "struck", "a", "popular", "tourist", "destination", "in", "Indonesia", ",", "killing", "at", "least", "14", "people", "."], "category": "", "language": "English"}
```


Or in python
```
import requests
url = 'https://nlp.wordgames.gr/api/analyze'
text = """
Indonesia earthquake: 14 dead on tourist island of Lombok.
A powerful earthquake has struck a popular tourist destination in Indonesia, killing at least 14 people."
"""

res = requests.post(url, json={'text': text})

res.json()
Out[13]: 
{'category': '',
 'keywords': 'earthquake, indonesia, tourist, popular, lombok, strike, powerful, people, island, kill',
 'language': 'English',
 'named_entities': {'location': ['Indonesia'],
  'organization': ['Lombok'],
  'person': []},
 'part_of_speech': {'adjectives': ['dead', 'powerful', 'popular'],
  'nouns': ['earthquake', 'tourist', 'island', 'destination', 'people'],
  'verbs': ['has', 'struck', 'killing']},
 'sentences': ['Indonesia earthquake: 14 dead on tourist island of Lombok.',
  'A powerful earthquake has struck a popular tourist destination in Indonesia, killing at least 14 people.'],
 'summary': '',
 'text': '<span class="tooltip" data-content="POS: PROPN<br> LEMMA: indonesia<br> DEP: compound" style="color: red;" >Indonesia </span><span class="tooltip" data-content="POS: NOUN<br> LEMMA: earthquake<br> DEP: dep" >earthquake </span><span class="tooltip" data-content="POS: PUNCT<br> LEMMA: :<br> DEP: punct" >: </span><span class="tooltip" data-content="POS: NUM<br> LEMMA: 14<br> DEP: nummod" style="color: red;" >14 </span><span class="tooltip" data-content="POS: ADJ<br> LEMMA: dead<br> DEP: ROOT" >dead </span><span class="tooltip" data-content="POS: ADP<br> LEMMA: on<br> DEP: prep" >on </span><span class="tooltip" data-content="POS: NOUN<br> LEMMA: tourist<br> DEP: compound" >tourist </span><span class="tooltip" data-content="POS: NOUN<br> LEMMA: island<br> DEP: pobj" >island </span><span class="tooltip" data-content="POS: ADP<br> LEMMA: of<br> DEP: prep" >of </span><span class="tooltip" data-content="POS: PROPN<br> LEMMA: lombok<br> DEP: pobj" style="color: red;" >Lombok </span><span class="tooltip" data-content="POS: PUNCT<br> LEMMA: .<br> DEP: punct" >. </span><span class="tooltip" data-content="POS: DET<br> LEMMA: a<br> DEP: det" >A </span><span class="tooltip" data-content="POS: ADJ<br> LEMMA: powerful<br> DEP: amod" >powerful </span><span class="tooltip" data-content="POS: NOUN<br> LEMMA: earthquake<br> DEP: nsubj" >earthquake </span><span class="tooltip" data-content="POS: VERB<br> LEMMA: have<br> DEP: aux" >has </span><span class="tooltip" data-content="POS: VERB<br> LEMMA: strike<br> DEP: ROOT" >struck </span><span class="tooltip" data-content="POS: DET<br> LEMMA: a<br> DEP: det" >a </span><span class="tooltip" data-content="POS: ADJ<br> LEMMA: popular<br> DEP: amod" >popular </span><span class="tooltip" data-content="POS: NOUN<br> LEMMA: tourist<br> DEP: compound" >tourist </span><span class="tooltip" data-content="POS: NOUN<br> LEMMA: destination<br> DEP: dobj" >destination </span><span class="tooltip" data-content="POS: ADP<br> LEMMA: in<br> DEP: prep" >in </span><span class="tooltip" data-content="POS: PROPN<br> LEMMA: indonesia<br> DEP: pobj" style="color: red;" >Indonesia </span><span class="tooltip" data-content="POS: PUNCT<br> LEMMA: ,<br> DEP: punct" >, </span><span class="tooltip" data-content="POS: VERB<br> LEMMA: kill<br> DEP: advcl" >killing </span><span class="tooltip" data-content="POS: ADV<br> LEMMA: at<br> DEP: advmod" style="color: red;" >at </span><span class="tooltip" data-content="POS: ADV<br> LEMMA: least<br> DEP: advmod" style="color: red;" >least </span><span class="tooltip" data-content="POS: NUM<br> LEMMA: 14<br> DEP: nummod" style="color: red;" >14 </span><span class="tooltip" data-content="POS: NOUN<br> LEMMA: people<br> DEP: dobj" >people </span><span class="tooltip" data-content="POS: PUNCT<br> LEMMA: .<br> DEP: punct" >. </span>',
 'text_tokenized': ['Indonesia',
  'earthquake',
  ':',
  '14',
  'dead',
  'on',
  'tourist',
  'island',
  'of',
  'Lombok',
  '.',
  'A',
  'powerful',
  'earthquake',
  'has',
  'struck',
  'a',
  'popular',
  'tourist',
  'destination',
  'in',
  'Indonesia',
  ',',
  'killing',
  'at',
  'least',
  '14',
  'people',
  '.']}
```