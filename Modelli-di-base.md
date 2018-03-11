**Asquicino -- Modelli di base**

***

Un ClothesElement e' una modello con i seguenti campi base:
* code 
* name*
* img*
* brand (nullable)
* description (nullable)
* colour (lista) 
* season (lista)
* style (lista)
* active (bool, True by default) 
* layer (list) (per identificare lo strato del vestito. Un vestito potrebbe essere adatto a stare in uno o piu layer)

Un Trouser e' un modello che eredita ClothesElement con i seguenti campi:
* material (nullable)
* size (nullable)
* jeans (bool, False by default) 
* length (nullable)

Una Shoe e' un modello che eredita ClothesElement con i seguenti campi:
* material (nullable)
* size (nullable)
* trainers (bool, False by default) 
* heels (bool, False by default) 
* boots (bool, False by default) 
* flipflop (bool, False by default) 
Puo essere una scarpa da ginnastica, un tacco, un sandalo, un infradido, etc

Una Shirt e' un modello che eredita ClothesElement con i seguenti campi:
* material (nullable)
* size (nullable)
* short_sleeved (bool, False by default) 
* shirt (bool, False by default)
Puo essere una maglietta, un maglione, una camicia, una canottiera etc

Una Jacket e' un modello che eredita ClothesElement con i seguenti campi:
* material (nullable)
* size (nullable)
* length (float) 
Puo essere una giacca, un giubbino, un giaccone etc


***
