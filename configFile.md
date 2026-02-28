// Zed settings
//
// For information on how to configure Zed, see the Zed
// documentation: https://zed.dev/docs/configuring-zed
//
// To see all of Zed's default settings without changing your
// custom settings, run `zed: open default settings` from the
// command palette (cmd-shift-p / ctrl-shift-p)
{
  "buffer_font_family": "JetBrainsMono Nerd Font Mono",
  "vim_mode": false,
  "agent": {
    "use_modifier_to_send": true,
    "default_model": {
      "provider": "openai",
      "model": "gpt-5"
    }
  },
  "icon_theme": "Material Icon Theme",
  "minimap": {
    "show": "auto"
  },
  "inlay_hints": {
    "enabled": true,
    "show_value_hints": true,
    "show_type_hints": true,
    "show_parameter_hints": true,
    "show_other_hints": true,
    "show_background": false,
    "edit_debounce_ms": 700,
    "scroll_debounce_ms": 50,
    "toggle_on_modifiers_press": {
      "control": false,
      "alt": false,
      "shift": false,
      "platform": false,
      "function": false
    }
  },
  "toolbar": {
    // "breadcrumbs": false
    // "quick_actions": true,
    // "code_actions": true,
    // "selections_menu": true
  },
  "base_keymap": "VSCode",
  "ui_font_size": 18,
  "buffer_font_size": 18,
  "theme": {
    "mode": "system",
    "light": "One Light",
    "dark": "Ayu Glass Dark"
  },

  "show_completions_on_input": true,
  "use_on_type_format": true,
  "formatter": "auto",
  "format_on_save": "on",
  "auto_indent_on_paste": true,
  "auto_install_extensions": {
    "python": true,
    "rust": true
  },

  //// Biomeではなく、Prettier+ESLintを使う
  // /  Biomeを使いたい場合はこちら（https://github.com/ilyannn/zed-settings/tree/main）を参照して設定すれば
  "languages": {
    "TypeScript": {
      "format_on_save": "on",
      "code_actions_on_format": {
        // "source.fixAll.eslint": true
        "source.organizeImports.biome": true,
        "source.fixAll.biome": true
      },

      "prettier": {
        "allowed": true,
        "plugins": ["prettier-plugin-tailwindcss"]
      }
    },
    "TSX": {
      "format_on_save": "on",
      "code_actions_on_format": {
        // "source.fixAll.eslint": true
        "source.organizeImports.biome": true,
        "source.fixAll.biome": true
      },
      "prettier": {
        "allowed": true,
        "plugins": ["prettier-plugin-tailwindcss"]
      }
    },
    "Rust": {
      "format_on_save": "on",
      "code_actions_on_format": {
        // "source.fixAll.rust-": true // これできる？？ 俺が適当に書いた
      }
    },
    "Python": {
      "format_on_save": "on",
      "language_servers": ["ty", "ruff", "basedpyright"],
      "formatter": [
        {
          "code_action": "source.organizeImports.ruff"
        },
        {
          "language_server": {
            "name": "ruff"
          }
        }
      ]
    }
  },
  // "lsp": { // Clippy 遅すぎるから一旦オフにした
  //   /// Rust Analyzer, Clippy
  //   "rust-analyzer": {
  //     "initialization_options": {
  //       "checkOnSave": true,
  //       "check": {
  //         "command": "clippy"
  //       }
  //     },
  //     "settings": {}
  //   },

  //   "ty": {}
  // }

  /* MCP サーバー */
  // shadn/ui
  "context_servers": {
    "shadcn": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.shadcn.io/api/mcp"],
      "env": {}
    }
  }
}
