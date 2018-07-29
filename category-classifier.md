## how category is predicted

A category can be predicted for each text provided, as long as a trained model exists. We've used [fastText](https://fasttext.cc) and trained a Greek model (soon will be released). Training has was made on 20.000 articles of Greek online newspapers, all belonging to one of the following labels: Αθλητισμός, Ελλάδα, Επιστήμη, Κόσμος, Οικονομία, Περιβάλλον, Πολιτική, Τέχνες, Υγεία . Accuracy has been around 88%, thus the results are very successful on Greek texts and specially if they are news items. 

Along with the Greek model, we plan to release instructions in order to train other language models with fastText. 