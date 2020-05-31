Brainstorming notes for feature designs.

# Project/Context Filtering
* Hiding unmatched lines
  * Can lines in a text document be hidden using the API? preferably with line numbers preserved and some way to restore to the original view. It should not edit the document
  * Perhaps a separate view with a tree of tasks branching off projects and contexts (duplicates in different branches ok)
  * If not a tree, just a separate view with the list of tasks for the given project/context
  * <strike>A hack could be to use the folding mechanism, but I'd prefer just to hide the lines instead of collapse them. There's no hierarchy to the tasks, so folding doesn't make that much sense.</strike>
  * Virtual documents?
