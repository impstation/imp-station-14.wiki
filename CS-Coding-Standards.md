Just a couple notes to remember when working with CS.
* Organise your usings alphabetically. Any upstream usings should be at the top, and our ported usings should be commented underneath. Same goes for dependencies.
* Use `// imp` to comment on _any non-impstation file_ where you make edits. This includes changes to files we port from other downstreams.
* Similarly, if you're porting from somewhere else, leave a comment indicating where that section of code is from.
* **Do not touch upstream files unless you absolutely have to.** Sometimes it's inevitable, but working in our own namespace is really preferred.