
### line_editor

This is a branch off of main implementing the ability to create a **ReedlineEditor** with all of the default setup in place...

```rust
        let mut line_editor = ReedlineEditor::new();
``` 

### integrate_nucompleter

This is a branch off of buffer... and we clean up and add shell.rs

### buffer

This brings buffer.rs into the mix which is a replacement for script.rs with the same interface as process_script.

### nu_completion

This brings the nu-completer crate into the repository so local changes can be made to this crate outside of the release.  This branch will track main and be a few commits ahead of main with the additional functionality of the nu-completer crate broken out into this branch.

