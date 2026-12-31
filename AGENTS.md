# AGENTS.md

Instructions for AI agents working on this ROS package, which `README.md` describes.

## 🌐 Project Overview

This public repository is a fork of https://github.com/FCSC/wrs_gazebo_worlds, a catkin package with the Gazebo world and models of the Future Convenience Store Challenge of the World Robot Summit 2020.
It holds no code and no node.

- `worlds/wrs_fcsc2020.world`: The world, which includes the models by name.
- `models/<name>/`: One model per folder, with `model.config`, `model.sdf`, and its mesh under `meshes/`, apart from the floors and walls that `model.sdf` draws as a plain box or cylinder.
- `sources/wrs_fcsc2020.3dm`: The CAD file of the meshes, for Rhinoceros.

## 🛡️ Model Rules

- Follow the naming rules of `CONTRIBUTING.md`, and keep the name of a model the same in its folder, `model.config`, `model.sdf`, and the world.
- Keep the `.dae` and `.3dm` files in Git LFS, as `.gitattributes` sets, and install it before cloning, from https://git-lfs.com/.
- Never edit a mesh by hand, since it comes from the CAD file.
- Keep the changes of this fork small, since the original belongs to another organization, and never open a pull request there without the owner's word.
- Keep `LICENSE` as it is, since the models follow the terms of the World Robot Summit.

## 🧪 Checking Commands

- Check that the XML files are well formed with `xmllint --noout package.xml worlds/*.world models/*/model.*`.
- Open the world in Gazebo with `GAZEBO_MODEL_PATH` set as `README.md` shows, on a machine with ROS, and say so plainly when that was not possible.

## 🤝 Working Rules

- Ask the owner before every `git add`, `git commit`, `git push`, `git merge`, `git rebase`, `git reset`, and branch deletion, and show the diff first.
- Treat a permission as given for one change only, and leave every other change in the working tree for the owner to review.
- Match the commit messages of the history, which are one imperative sentence that opens with a capital and has no type prefix, such as `Adjust model materials`.
- Close a commit written by an agent with `Co-authored-by: <agent and model> <noreply address>` after a blank line, while the owner stays the author.
- Never delete `main` or `dev`, the two permanent and protected branches.
- Work on `dev`, the principal working branch, and start a branch from the latest `dev` of the remote only for unattended work or when the owner asks for one, named `<type>/<description>` with a description that opens with an imperative verb, such as `fix/update-readme-links`, and leave the older branches of the remote alone.
- Never push to `main` directly, since `main` is the default branch, holds the stable version, and receives `dev` only when the owner asks.
- Treat `main` and `dev` as the branches of the owner in this fork, since the original repository keeps `master` as its default branch.
- Leave `master` in the submodule commands of `README.md`, since they do not clone this fork.
- Never put a secret, such as a token, a password, or an API key, in a tracked file, a commit message, or a log.
- Change only what was asked, match the style of the file, and never reformat a line that the change does not touch.
- Keep every working file, such as a script, a download, a log, or a draft, in the folder `_tmp/` at the root of the repository, which Git ignores, and never in `/tmp`, in another folder outside the repository, or in the scratch folder that an agent proposes, since a restart of the computer can erase them.
- Empty `_tmp/` once its content has served, and move out first whatever is worth keeping.
- Write documentation and comments in US English, with one sentence per line, code in backticks, and no em dash, en dash, or semicolon in prose.
- Link every mention of a section or a page to it, with its title as the text of the link, such as `[Branch Names](#branch-names)` in the same file and `[Branch Names](source-code.md#branch-names)` from another file.
- Write the address of a section as its heading in lowercase, with a hyphen for each space and without punctuation or emoji, so that `## 🔐 Signing Key` gives `#-signing-key`.
- Copy the address of a section from its rendered page when the emoji of its heading is one such as `⚙️` or `🗂️`, since such an emoji leaves an invisible character in the address.
- Keep `README.md` true to what the repository holds today, and say plainly what was not checked.
