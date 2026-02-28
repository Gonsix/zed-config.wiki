// Zed keymap
//
// For information on binding keys, see the Zed
// documentation: https://zed.dev/docs/key-bindings
//
// To see the default key bindings run `zed: open default keymap`
// from the command palette.
[
  {
    "context": "Workspace",
    "bindings": {
      "cmd-shift-g": "git_panel::ToggleFocus",
      "cmd-p": "command_palette::Toggle"
    }
  },
  {
    "context": "Editor",
    "bindings": {
      "shift-space": "editor::ShowCompletions",
      "cmd-j": "pane::ActivatePreviousItem",
      "cmd-k": "pane::ActivateNextItem",
      "ctrl-d": "pane::CloseActiveItem"
    }
  },
  // {
  //   "context": "Editor && vim_mode == insert",
  //   "bindings": {
  //     // "j k": "vim::NormalBefore"
  //     "shift-space": "editor::ShowWordCompletions"
  //   }
  // }

  {
    // "context": "Workspace", // context をコメントアウトすることで、default設定を上書きできた <global>を上書きした
    "bindings": {
      "cmd-o": "file_finder::Toggle"
      // "cmd-shift-o": "workspace::Open"
    }
  },
  {
    "context": "Workspace",
    "bindings": {
      "cmd-j": null
    }
  }
]
