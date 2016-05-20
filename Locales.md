The Locales map contains the different languages that the WAKT application has been translated to. Currently the only languages is Swedish and English. These are contained in a json file.

The file _translation.json_ should have the same structure for each language: A list of objects (generally one for each html page) with a key/value-pair for each string.

Example structure:

	{
		“page1.html”: {
			“key1”: “value1”,
			“key2”: “value2”
		},
		“page2.html”: {
			“key3”: “value3”
		}
	}
