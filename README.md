# empty-tortilla requests

Where to ask for something in [empty-tortilla](https://empty-tortilla.com/), the headless web
components, or in its [CSS themes](https://css-themes.empty-tortilla.com/): a new component, a
prop, an event, a part, a change in how something behaves, a new theme. One place for all of
it, so that nothing is asked twice.

**[Open a request](https://github.com/empty-tortilla/requests/issues/new/choose)** ·
[See what has been asked](https://github.com/empty-tortilla/requests/issues?q=is%3Aissue)

## How to ask

1. **Search first**, open and closed. If it is there, add a 👍, and a comment only if your case
   is a different one.
2. **One request per issue.**
3. **Keep it short.** It should fit on one screen: what you need, the smallest change that
   would do, what you do for now. No background, no list of benefits, no implementation plan.
4. **Write it yourself.** A few plain sentences from the person who needs the thing say more
   than a page a model wrote. If a tool drafted it, read it, cut it down, and say so.

There are three forms:

| Form                                                                                                | For                                                                                    |
| --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [Feature or change](https://github.com/empty-tortilla/requests/issues/new?template=1-feature.yml)   | A prop, an event, a slot, a part or a behaviour of a component; something in a package |
| [New component](https://github.com/empty-tortilla/requests/issues/new?template=2-new-component.yml) | A component the library does not have                                                  |
| [Theme](https://github.com/empty-tortilla/requests/issues/new?template=3-theme.yml)                 | A new theme, or a change to the themes                                                 |

Each asks for this, and nothing more:

| Field              | What goes in it                                                             |
| ------------------ | --------------------------------------------------------------------------- |
| Component or Theme | Which one, by name                                                          |
| Need               | One or two sentences: what you are building and what stops you. A real case |
| Proposal           | The smallest change that would do, by name. A sketch of ten lines at most   |
| Today              | What you do instead for now. One sentence                                   |
| Written by         | Yourself, or drafted by a tool and read by you                              |

Title it `<component>: <what, in a few words>`: `button: a loading state`.

A request is a proposal, not a promise. The library ships behaviour and never a look, so a
request for a default style is a request for the themes.

## What does not go here

| It is                                          | It goes                                                                                                                                                                                     |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A bug: something documented that does not work | The issues of the repository it is in: [the library](https://github.com/empty-tortilla/empty-tortilla/issues/new/choose), [the themes](https://github.com/empty-tortilla/css-themes/issues) |
| A vulnerability                                | Privately, never in public: [SECURITY.md](https://github.com/empty-tortilla/empty-tortilla/blob/HEAD/SECURITY.md)                                                                           |
| A question about how to use something          | The docs: [the library](https://github.com/empty-tortilla/empty-tortilla#readme), [the themes](https://css-themes.empty-tortilla.com/guides/)                                               |

## Agents and LLMs

Requests written by people are preferred. An agent does not open one on its own: it tells the
person it works for what is missing, offers a draft, and posts only what that person has read
and asked it to post.

The rules for an agent, and the template as Markdown, are in
[request.md](https://github.com/empty-tortilla/llm-docs/blob/HEAD/request.md) of
[empty-tortilla/llm-docs](https://github.com/empty-tortilla/llm-docs), beside the rest of what
an agent needs: [using the components](https://github.com/empty-tortilla/llm-docs/blob/HEAD/use.md),
[using the themes](https://github.com/empty-tortilla/llm-docs/blob/HEAD/themes.md) and
[contributing](https://github.com/empty-tortilla/llm-docs/blob/HEAD/contribute.md).
