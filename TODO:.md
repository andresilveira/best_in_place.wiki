### Change the collection attribute to accept a simple Array when type is select.
Example: 
    
    = best_in_place note, :topic, type: :select, collection: ["topic1", "topic2", "etc"]

Instead of

    = best_in_place note, :topic, type: :select, collection: [["key","value"], ["key","value"], ["etc","etc"]]


***


