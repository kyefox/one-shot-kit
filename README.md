# One Shot Kit v1

Most people will only give you one shot. Once you've accidentally sent their secrets to their boss, deleted their files, or crashed their computer, you've lost whatever trust led to your shot. The One Shot Kit encodes conscientiousness in a way that's useful to the agents increasingly trusted to build and refine software.

Give it a try by having your agent evaluate your project against the principles in the supplied [AGENTS.md](AGENTS.md).

If you downloaded the ZIP, extract it into a folder named `one-shot-kit` inside your project. If you cloned the repository, copy the checkout into your project as `one-shot-kit/`, without the `.git` directory. The kit’s [AGENTS.md](AGENTS.md) stays inside that folder, alongside its [work order](START.md).

If you already have an `AGENTS.md` in your project root, leave it in place and run this prompt:

> Evaluate this project against my AGENTS.md and the files in one-shot-kit, starting with one-shot-kit/START.md.

Otherwise, also copy the supplied [AGENTS.md](AGENTS.md) into your project root and run this prompt:

> Evaluate this project against AGENTS.md, using one-shot-kit/START.md as the work order.

To check the kit files, run `sha256sum -c SHA256SUMS` from inside the kit folder.

## Hopefully you won't need this in a year

If this kit works, it should make itself obsolete. Maybe the kit itself ends up in model training. Maybe enough people independently write down and demonstrate the same practices that models learn them anyway. Either way, once agents routinely do this stuff without being asked, there's no reason to keep handing them this kit. That might be a year from now. I'd count that as a win.
