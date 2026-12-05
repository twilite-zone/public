# Reading from outside

A graph can ask for one reading from outside Twilite, and only a person can make it happen.

**The parts.** A *content card* holds the reading. A *Method* says which operation it wants and what to send. An *invokes edge* from the card's `invokes` port to the Method says where the answer goes. The person presses the card's Refresh.

**What the graph can and cannot say.** A Method names an operation by its id and version, such as `weather.current@2`, and the numbers it sends. It never names a web address, a header or a key. Twilite keeps a short list of operations it has reviewed, each with its fixed address, its input, its output and its limits. A graph cannot add to that list or change an entry. An operation that is not on the list fails closed.

**What happens on a press.**

1. The person presses Refresh. Nothing else can start it: not opening the graph, not a change, not an event, a Bridge, an agent, a dry run or a timer.
2. Twilite shows exactly what would be sent, to whom, and where the answer will go, in words it wrote, not words from the graph.
3. The person approves once, or approves and remembers. A remembered approval covers that account, that graph and Method, those inputs, that provider and that card, in that browser, until any of them changes.
4. Twilite sends one request, checks the answer against the operation's own rules, and writes it to the one card. Nothing else in the graph changes.
5. If the answer is wrong or does not arrive, the card keeps its last good reading and says the refresh failed. Nothing is retried.

**What is kept with a reading.** The value, when it was received, which operation and provider answered, the credit the provider asks for, and the inputs that were sent. A sample reading is marked as a sample, so it cannot pass for a real one.

**Limits today.** Only public reads that need no key and no sign-in at the provider. The request goes from the person's browser, so the provider sees the person's network address; the confirmation says so. Anything that needs a key, writes something, costs money or runs while no one is there is not available, and is not promised.

**Why a person, always.** A reading leaves the machine and a provider learns something. That is a decision for the person whose graph it is, made each time or remembered by them on purpose, never made for them by what a graph says.
