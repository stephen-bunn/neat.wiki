# Engine
Initialized by the client. Responsible for handling data transfer through schedules, requesters, translators, and transactions. Single instance that runs on its own thread. Contains list of unique schedulers (ex. validators before the translators), middle wears, and a record pipe.  
# Scheduler
Each scheduler has one requester that it's responsible for. Arbitrary amount can live in memory. Has a blinker signal that is responsible for signaling the engine when a requester should be called. It's the engine's responsibility at that point to make the requester call. The scheduler's signal send has to send a self-reference.
# Requester
A requester's objective is to retrieve information from a single device. Also has a signal that is called whenever information is retrieved from the device -- has to send another self reference of the requester as well as the data that is retrieved.  
# Translator
A translator's job is to take whatever device-specific input from a request and translate it into the record JSON. Should be somewhat atomic and should immediately return the translation through the translate method.  
# Transaction
A transaction's purpose is to take queued items in the record pipe and puts them in whatever transactions are registered for the engine. 