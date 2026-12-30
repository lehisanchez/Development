# Documentation

Rules for agents who write documentation for a Ruby on Rails 8 application, whether its readers are the developers who work on it or the people who use it. They follow [Diátaxis](https://diataxis.fr/), which sorts documentation by what the reader needs at that moment. Diátaxis doesn't make the facts right, so the parts below about finding, placing and testing them in a Rails app are additions to it.

The rules cover `README.md`, the pages in `docs/`, API documentation, and help pages inside the app. `CHANGELOG.md` follows [changelog.md](changelog.md). Code comments and files written for agents, such as `AGENTS.md` and `docs/agents/`, are outside their scope.

A page is finished when it serves one kind of reader with one kind of need, every fact and step in it has been checked against the app, and the checks in [Verify](#verify) pass.

## Choose the type

Two questions decide the type. Does the content guide what the reader does, or tell them how things are? And is the reader studying, to build up skill, or working, and using the skill they have?

| Type | Content | The reader is | It answers | Form |
|---|---|---|---|---|
| Tutorial | Action | Studying | "Can you teach me to…?" | A lesson |
| How-to guide | Action | Working | "How do I…?" | Steps towards a goal |
| Reference | Knowledge | Working | "What is…?" | Dry description |
| Explanation | Knowledge | Studying | "Why…?" | Discussion |

One subject reads differently in each. These invented examples are for developers:

| Type | Title | Opening |
|---|---|---|
| Tutorial | Send your first reminder | In this tutorial, we will book an appointment and watch the app send its reminder. First, start the app with `bin/dev`. |
| How-to guide | How to resend reminders after a mail outage | This guide shows you how to retry the reminders that failed while the mail provider was down. You need access to the production console. |
| Reference | Reminder settings | `REMINDER_LEAD_HOURS`: how many hours before an appointment its reminder is sent. A whole number from 1 to 168. Default: `24`. |
| Explanation | About reminder timing | Reminders go out a day ahead. Shorter notice leaves no time to offer the slot to someone else, and longer notice is easier to forget. |

For users of the same app, the four might be "Book your first appointment", "How to move an appointment", "Roles and permissions" and "About cancellation fees".

Two pairs are easy to confuse:

- **Tutorial or how-to guide:** difficulty doesn't separate them. A tutorial can teach something advanced, and a guide can cover a routine chore. Ask whether the reader wants to learn or to get something done.
- **Reference or explanation:** ask whether the reader would open the page in the middle of a task, or after stepping away from it to think.

**Requests that name a subject.** "Document the CSV import" doesn't say what the reader needs. List the questions people would ask about it, sort them with the table, and write the pages that answer real ones. Few features need all four. Tell the user which you wrote and which others seem worth adding.

**Paragraphs that drift.** When part of a page answers a different kind of question, move it to a page of that type and link to it. Someone following steps loses their place in a discussion, and someone looking up a value can't find it inside a story. A little is fine where it serves the page: one sentence of reason in a tutorial, a warning in a guide, a short example in reference.

## Know the reader

Each page is for one of these readers. If two of them need the same subject, write two pages.

| Reader | Already knows | Name things by |
|---|---|---|
| Developers, including those who deploy the app | Ruby and Rails, but not this app | Class, file, command and setting, in backticks |
| API clients | HTTP, but not Rails, and they can't see the code | Path, parameter and status code, in backticks |
| Users | Their own work, but nothing about how the app is built | The label on the page, in bold: "Select **Save**" |

- For developers, write about this app, and link to the [Rails Guides](https://guides.rubyonrails.org/) or a gem's own documentation for what those do by themselves.
- For users, copy labels from the view or `config/locales/`, and mention the role a step needs if not everyone sees the button.
- If the app has no place for users' documentation yet, ask the user where it should go. A help section adds routes and pages to the app, and they may prefer a separate site. Help pages inside the app are views, so [accessibility.md](accessibility.md) applies to them.

## Tutorials

A tutorial is a lesson. The reader learns by doing, and the writer is responsible for their success.

- Open with what the reader will make: "In this tutorial, we will…". Promise the result, which you can deliver, not what they will have learned.
- Lead along a single path and leave out options and alternatives. Each step is one concrete action with a result the reader can see.
- After each step, say what they should see, with real output, and point out what to notice in it. Where a mistake is likely, name its sign: "If the list is empty, you probably haven't loaded the seeds."
- Be explicit about the basics: where to type a command, which page to open, how long to wait.
- Give a reason in one sentence at most, and link to the explanation. Explaining more interrupts the doing, which is what teaches.
- Write as "we", and close by naming what the reader has built.
- Make it safe and repeatable. Use development data, and give the reader a way back to the start. For developers that is `bin/rails db:reset`; say that it deletes everything in their development database and loads the seeds again.
- It has to work every time, for every reader, because nobody is there to help when it doesn't. Start from a state every reader can reach, such as a fresh clone with seeds or a new account.

A change in the app can ripple through a whole tutorial, so tutorials cost more to keep correct than any other page. A system test that takes the same steps shows when one has broken.

## How-to guides

A how-to guide gives directions to someone who knows what they want and has the basic skills to do it.

- Title it with the goal, starting with "How to": "How to import clients from a spreadsheet". "Importing clients" could be about whether to, and "Client import" could be about anything.
- Start from what a person wants to get done, not from a screen or a command. "Open **Import**, choose a file and select **Import**" repeats what the page already shows. The reader needs to know which columns the file must have, what happens to clients who are already in the app, and how to undo a bad import.
- Open with what the guide achieves and what it requires, such as a role, a credential or console access: "This guide shows you how to…".
- Keep to action, which includes decisions. Real cases vary, so use conditions: "If the job failed because the address was wrong, correct it first. Otherwise, retry the job."
- Order the steps the way the reader works, with as few switches as possible between browser, editor and console.
- Start and stop where it makes sense for the task. A guide doesn't have to run from installation to the end, and it links to reference for the full list of options.
- Put a warning before the step it belongs to when the step can't be undone. Say how to tell that the task succeeded.

## Reference

Reference describes the app for someone who looks something up while working. They consult it and trust it, and they don't read it through.

- Follow the structure of the thing described, such as the order of the API's resources or of the settings in a file. Gaps then show.
- Give every entry the same parts in the same order, in the same words.
- State what the page covers, then cover all of it. Readers take a missing setting to mean that there is none.
- Describe neutrally, including limits, errors and hard rules: "Must be unique within an account." Reasons, advice and steps go on other pages.
- Add a short example where it shows usage faster than a description does.

Copying what the code already states creates a second version that goes out of date. Generate it, or point to it, and write down what it doesn't say:

| Page | Take the facts from | Add |
|---|---|---|
| API endpoints | `bin/rails routes -g api`, `params.expect` in the controllers, integration tests | Purpose, authentication, limits, an example response, every error |
| Settings | `git grep -nw ENV`, `config/deploy.yml`, uses of `Rails.application.credentials` | Effect, format, default, what happens without it |
| Data model | `db/schema.rb`, validations, enums | What a record stands for, what each state means, units |
| Scheduled jobs | `config/recurring.yml`, `app/jobs/` | What depends on the job, whether it is safe to run twice |
| Roles and permissions | Authorization code and its tests | The names users see for each role and action |

List credentials and secrets by name only. The code that uses them shows the names, so there is no need to decrypt or print the values.

## Explanation

Explanation helps someone understand a subject. They read it away from the work, to think.

- Bound it with one "why" question, since nothing else limits its length: "Why do we keep cancelled appointments?"
- Choose a title that works after the word "About": "About cancelled appointments".
- Give context: the decision, its history, the constraints, and the alternatives with what speaks for them. Connect the subject to other parts of the app.
- Opinions belong here, with their reasons: "We prefer X because… Y would suit an app that…"
- Link to steps and lists of settings instead of including them.

**Take reasons from people and records.** Code shows what was built, not why. Look in `git log`, pull requests, specs and decision records, and ask the user when they don't say. If nobody knows, write that the reason isn't recorded. A guess reads like a fact, and later decisions get built on it.

## Where pages go

- **`README.md` is the front door.** It says what the app does and for whom, gives the shortest way to get it running, and links to the other pages. It is the one page that mixes types, so keep each part to a few lines. If it is still the text that Rails generated, replace it.
- **`docs/` starts flat.** Name each file after its title, such as `docs/how-to-resend-reminders.md`, and link it from the README or another page.
- **Folders come later.** Once the list is hard to scan, group pages by type in `docs/tutorials/`, `docs/how-to/`, `docs/reference/` and `docs/explanation/`, separating pages for different readers. Create a folder when it has pages to hold. Empty sections and "coming soon" pages send readers to nothing.
- **Follow an arrangement that already exists**, and suggest a different one to the user separately.

## Changing existing documentation

Work in small steps that each leave the documentation better and complete. Take the page or paragraph in front of you and ask which need it serves, how well, and which single change would help most. Make that change and finish it. Structure improves as pages do, so a rewrite or reorganization of everything is something to propose to the user, not to start.

When a code change alters behavior, update the pages that describe it in the same pull request. Search for the old label, setting, path or command with `git grep -nF "<old name>"`. If a tutorial touches the changed behavior, run all of it again, not just the step that mentions it.

After renaming or moving a page, search for its old file name and correct the links.

## Style

- Describe the app as it is. Words such as "now", "new" and "no longer" tell the story of a change, which belongs in the changelog.
- Use one word for one thing, the word the app itself uses.
- Put commands in their own code block without a `$`, so that they can be copied. Show output in a separate block.
- Invent example data: made-up names, `example.com` addresses, `YOUR_API_KEY`. Keep real customers, credentials and internal host names out, as documentation is often read more widely than code.
- Let link text name its target: "Reminder settings", not "here".
- Use a screenshot only when words can't show the thing, because it goes out of date without anyone noticing. Give it alt text.

## Verify

1. **Type:** ask the two questions from [Choose the type](#choose-the-type) about each paragraph. Any that gives a different answer from the rest of the page has moved, or is down to a sentence and a link.
2. **Facts:** look up every path, command, setting, route and label on the page in the code.
3. **Steps:** follow tutorials and guides from the state they assume, running each command and using each page in a browser. Compare what you see with what the page promises.

   Test a developer tutorial in a fresh clone. A clone uses the same development database as the original, so give it one of its own before running anything, and remove it afterwards:

   ```sh
   export DATABASE_URL=postgres:///docs_check
   bin/setup --skip-server
   # follow the tutorial
   bin/rails db:drop
   unset DATABASE_URL
   ```

   Leave steps that act on production or contact real people unrun, and check them against the code instead.
4. **Links:** this prints every relative link in `README.md` and `docs/` whose file is missing, and nothing when all are correct:

   ```sh
   ruby -e '
     Dir["README.md", "docs/**/*.md"].each do |page|
       text = File.read(page).gsub(/^ *(`{3,}).*?^ *\1/m, "").gsub(/`[^`\n]*`/, "")
       text.scan(/\]\(([^)\s#]+)/).flatten.grep_v(/\A[a-z]+:/).each do |link|
         puts "#{page}: #{link}" unless File.exist?(File.expand_path(link, File.dirname(page)))
       end
     end
   '
   ```

When you report the work, name the steps you didn't run and the facts you couldn't confirm.
