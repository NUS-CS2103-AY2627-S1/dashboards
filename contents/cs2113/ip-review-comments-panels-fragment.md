
%%[This page was last updated on Sep 06 2026]%%

    
<panel type="info"  collapsed>
<div slot="header">

### 1. SEOW..NARD `@ranoot` (22 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3910695042" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Excellent choice in removing printing the banner everytime, this will improve the user experience greatly.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3910743494" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Small consistency thing: the `banner` above wraps with the `+` leading each
continuation line, but this one trails the `+` at the end. Both are within the
standard, but would you consider using the leading style here too, so the two
adjacent declarations read the same way?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3910745769" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

`banner` and `greeting` are both nouns describing what the string holds, which
reads well. `exit` reads more like an action than a message — would `exitMessage`
or `farewell` fit better alongside the other two?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3910750021" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

The standard reserves SCREAMING_SNAKE_CASE for constants, and these are currently
local variables that happen to be `final`. Would it be worth hoisting them to
class-level `private static final String` fields? That makes the naming line up
with the standard, and it keeps `main` focused on the logic rather than on setup.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3910755669" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

`100` here is a magic number — a reader can't tell from this line whether it's a
deliberate cap or an arbitrary choice. Could it become a named constant, e.g.
`private static final int MAX_TASKS = 100;`? Bonus: the bound then has a name to
mention if you later add a "task list is full" check.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3910757731" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

I like this — the wrapped lines are indented 8 spaces from the parent as the
standard asks, and breaking before each `+` makes the output format easy to scan.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3910760390" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

This hardcodes `[X]` (and `[ ]` on line 53), while the `list` branch above builds
the same thing from `getStatusIcon()`. Was that deliberate? Reusing
`tasks[taskIndex].getStatusIcon()` here would keep the icon defined in one place,
so a future change to it can't leave these two messages out of sync.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3910763162" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Good — `isDone` follows the boolean-prefix convention, and `markAsDone()` /
`markAsNotDone()` are proper verb phrases. Easy to read.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3910764299" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Minor: the outer parentheses aren'te ? "X" : " ";'
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#pullrequestreview-5085554348" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#pullrequestreview-5085604236" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3910807235" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

`main` is about 60 lines now, past the ~30-line mark where the chapter suggests a
method starts carrying too much for a reader to hold at once. It's also mixing
abstraction levels (SLAP): the top-level "which command is this?" dispatch sits in
the same method as string concatenation and array bookkeeping.

Would extracting each case body help? Something like:

    case "list" -&gt; printTaskList(tasks, taskCount);
    case "mark" -&gt; markTask(tasks, input[1]);

`main` then reads as a list of the things the program can do, and each helper is
short enough to take in at a glance.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3910808862" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

This one took me a couple of passes to follow, and I think it's because the
returned array means two different things depending on the branch: for `mark` /
`unmark`, `formattedInput[0]` is the command word and `[1]` is the number; for
anything else, `[0]` is silently rewritten to be the *entire* line. That's one
variable doing two jobs, and the name `formatInput` doesn't hint at either of them.

Would separating the two ideas read more clearly — e.g. returning the command word
and the argument as distinct values, or splitting into `readLine()` and a small
`parseCommand()`? At minimum, a name like `readCommand()` would set the right
expectation, since this method reads from the scanner as well as formatting.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3910810770" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

An empty case body is easy to misread as an accidentally unfinished branch. Since
the real work only happens in `default`, could the whole switch become a guard, e.g.

    if (!isMarkCommand(formattedInput[0])) ``{``
        formattedInput[0] = input;
    ``}``

That way the reader only has to read the branch that actually does something.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3910812459" expanded>
<div slot="header">

**15 :fas-comment:**
</div>

Two things on this line:

- `list` is a collection, so a plural noun like `tasks` would signal that. It also
  collides with the `"list"` command string on line 45 — two nearby `list`s meaning
  different things is exactly the "visually similar but dissimilar" trip-up the
  chapter warns about.
- `100` is a magic number. A named constant such as `MAX_TASKS` would say whether
  it's a deliberate capacity limit or just a comfortable size.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3910813627" expanded>
<div slot="header">

**16 :fas-comment:**
</div>

I'd read this as a pattern across the method rather than a one-off: `listIdx`,
`markIdx`, `unmarkIdx` all abbreviate "index", and `listIdx` isn't really an index
— it's how many tasks are currently stored. `taskCount` says what it holds, and
spelling out `markIndex` / `unmarkIndex` costs three characters. Any reason you
preferred the shortened form?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3910815107" expanded>
<div slot="header">

**17 :fas-comment:**
</div>

These three comments describe what `formatInput` and the `while` condition already
say, and they sit *inside* the loop body rather than next to the code they
describe, so they read as slightly out of place. The chapter's suggestion is to
comment on WHAT and WHY rather than HOW — since the code here is already
self-explanatory, I'd just delete them.

Same for line 72's `// print input`, which sits above the branch that actually
*adds* a task — that one could actively mislead a future reader.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3910816751" expanded>
<div slot="header">

**18 :fas-comment:**
</div>

`concatenatedString` names how the value was built rather than what it is —
something like `taskListText` would tell the reader what they're looking at.

Separately, `String.format("%s \t %d.%s\n", concatenatedString, ...)` feeding the
accumulator back into itself is a little hard to unpick. Would a `StringBuilder`
with an `append` per task be more direct?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3910821436" expanded>
<div slot="header">

**19 :fas-comment:**
</div>

The `mark` and `unmark` bodies are the same four lines apart from the message and
the boolean. Would a single helper — `setDone(tasks, index, true/false)` — be worth
it, so a future change to how marking works only has to be made once?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3910821736" expanded>
<div slot="header">

**20 :fas-comment:**
</div>

The `mark` and `unmark` bodies are the same four lines apart from the message and
the boolean. Would a single helper — `setDone(tasks, index, true/false)` — be worth
it, so a future change to how marking works only has to be made once?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3910824111" expanded>
<div slot="header">

**21 :fas-comment:**
</div>

Small thing I noticed while reading `formatPrint`: it does `s.strip()` before
printing, so the leading `"\t "` in these argument strings is stripped straight
back off and has no effect. The indentation is coming entirely from `formatPrint`'s
own `"\t "` prefix.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#pullrequestreview-5085672575" expanded>
<div slot="header">

**22 :fas-comment:**
</div>

**Review Status:** COMMENTED

**Overall PR comment (post once, in the "Review summary" box)**

Nice, clean increment — the indentation, K&R braces, and 4-space wrapped-line
continuations all match the coding standard, and there are no tabs or trailing
whitespace anywhere. I especially like that every `if`/`for` body has braces even
where a single statement would have compiled; that's a common one to slip on.

I've left a few comments, mostly around naming and magic values. Nothing blocking.
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 2. MAIG..ILLE `@camimaigrot` (18 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3914304627" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

These type of strings could be constants.
'''suggestion
        final String divider = "    ____________________________________________________________";
'''
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3914308543" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

'''suggestion
    private static final int MAX_TASKS = 100;
'''
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3914318105" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Could refactor this into a new method, the block is hard to read :)
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3914325617" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Good for naming conventions.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3914329968" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

There might be a way that you don't have to type your spaces/tabs every time you write a new message.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3914341268" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Good idea to put this method in the Task class directly.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#pullrequestreview-5089877630" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED

Nice work! Only small formatting changes you could implement.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3914196454" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

'''suggestion
        int tasksIndex = 0;
'''
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3914234441" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Good to have this as a constant!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3914252849" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

It might be nice to not have to type those tabs/spaces every time :)
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3914261362" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

'''suggestion
            String[] lineParts = line.split(" ", 2);
'''
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#pullrequestreview-5089751587" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED

Great job! 
Nothing significant to change :)
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#discussion_r3914379587" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

Nice additive 👍 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#discussion_r3914382859" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

It's good to keep this safe.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#discussion_r3914394540" expanded>
<div slot="header">

**15 :fas-comment:**
</div>

You could use constants to name "X" and " " for readability (DONE_STATUS_ICON maybe).
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#discussion_r3914408547" expanded>
<div slot="header">

**16 :fas-comment:**
</div>

Very safe, good job 👍 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#discussion_r3914416428" expanded>
<div slot="header">

**17 :fas-comment:**
</div>

This block is quite long to read, you might be able to refactor some parts into a new method?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#pullrequestreview-5089967558" expanded>
<div slot="header">

**18 :fas-comment:**
</div>

**Review Status:** COMMENTED

Super safe code! Great job, only nit-picking on my side.
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 3. EUGE..QUEK `@Eugene3129` (18 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#discussion_r3910344740" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

I like how the code is well-commented here.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#discussion_r3910349207" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

I like how long line length is avoided here.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#discussion_r3910358280" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

I like how clean the code is here.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#discussion_r3910392634" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Good to keep all constants in uppercase.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#pullrequestreview-5085167651" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#discussion_r3910400737" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Should you avoid deep nesting in the code?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#discussion_r3910405957" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Should you leave a line space between variables and the process?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#discussion_r3910416785" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Should you use a method for each task? To avoid long methods or processes like this.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#discussion_r3910435943" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

I like how clean the code is here.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#discussion_r3910444927" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Do you think that your code needs more comments? To briefly describe what a certain part of the code is for.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#discussion_r3911060733" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

I like how the variables were named.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#pullrequestreview-5085230371" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#pullrequestreview-5085978774" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3910280947" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

Should line length be longer than 120 chars?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3910296948" expanded>
<div slot="header">

**15 :fas-comment:**
</div>

I like how each feature is split into different methods.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3910307500" expanded>
<div slot="header">

**16 :fas-comment:**
</div>

I like how clean the code is here.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3910320450" expanded>
<div slot="header">

**17 :fas-comment:**
</div>

I like how clean the code is here.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#pullrequestreview-5085098805" expanded>
<div slot="header">

**18 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 4. NGUY..KIET `@YoosnK` (30 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#discussion_r3911585520" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

this can be extracted to a printStarter() method
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#discussion_r3911605057" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

you should only let Bob handle the command loop, and you can split the UI, input reading, command handling and parsing to other classes
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#discussion_r3911611564" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

you can split this command handling into a separate Processor / Logic / CommandHandler class
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#discussion_r3911616478" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

you can create a TaskList class to contain the task arary and count. It should also handle adding tasks, and task checks
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#discussion_r3911624686" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

you may want to add a comma or semicolon before the " to:" to separate them further
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#discussion_r3911634402" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

You should update your user guide whenever a feature is added / changed
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#pullrequestreview-5086608997" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#pullrequestreview-5086631354" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#pullrequestreview-5086639813" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#pullrequestreview-5086645520" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#pullrequestreview-5086655218" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#pullrequestreview-5086666203" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#pullrequestreview-5086680727" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall, some extraction and minor style errors but the structure is good
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3911442872" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

You should update your user guide as you progress, not only the title
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3911494913" expanded>
<div slot="header">

**15 :fas-comment:**
</div>

You can create a TaskList class that contains the array and the count. It should handle adding tasks
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3911502792" expanded>
<div slot="header">

**16 :fas-comment:**
</div>

Your Cole class is handling too much work, input reading, managing the task array, UI, command handling, parsing, you might want to split these into different classes.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3911510327" expanded>
<div slot="header">

**17 :fas-comment:**
</div>

You can do "_".repeat(number) instead, also rename this to make it more specific, or put this inside a different method so that the naming is context-based.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3911512226" expanded>
<div slot="header">

**18 :fas-comment:**
</div>

can extract this into a printStarter() method
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3911522031" expanded>
<div slot="header">

**19 :fas-comment:**
</div>

For command handling, you should put how each command's handling into a separate method, like handleBye(), handleMarkOrUnmark(), and call it in the main loop, it will make the main code easier to read, and have higher abstraction level
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3911538895" expanded>
<div slot="header">

**20 :fas-comment:**
</div>

Add javadoc for each class that you implement, it lets other briefly know what a class does that is not already explicit from it's name.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3911542640" expanded>
<div slot="header">

**21 :fas-comment:**
</div>

Extract your code into methods/classes. main code should only handle the core loop
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#pullrequestreview-5086440756" expanded>
<div slot="header">

**22 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#pullrequestreview-5086501512" expanded>
<div slot="header">

**23 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#pullrequestreview-5086510535" expanded>
<div slot="header">

**24 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#pullrequestreview-5086518657" expanded>
<div slot="header">

**25 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#pullrequestreview-5086520986" expanded>
<div slot="header">

**26 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#pullrequestreview-5086532999" expanded>
<div slot="header">

**27 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#pullrequestreview-5086553876" expanded>
<div slot="header">

**28 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#pullrequestreview-5086558301" expanded>
<div slot="header">

**29 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#pullrequestreview-5086559200" expanded>
<div slot="header">

**30 :fas-comment:**
</div>

**Review Status:** CHANGES_REQUESTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 5. MIRA..FABE `@itsDoodlez` (15 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/15#discussion_r3920828803" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Magic number present in input.substring(5). Refactor to a constant.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/15#discussion_r3920829910" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Magic number present in input.substring(7). Refactor to a constant.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/15#discussion_r3920855456" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Blank lines needs to be consistent. This line needs to be removed.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/15#discussion_r3920859763" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

printLine() can be misleading. Suggest to use clearer names like printSeparator()
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/15#pullrequestreview-5097530565" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Mostly good code. A few magic numbers present.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/27#discussion_r3931772553" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

'''suggestion
    private final String dueTime;
'''
Make the field name easier to understand
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/27#discussion_r3931778241" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

'''suggestion
    private final String startTime;
    private final String endTime;
'''
more descriptive parameters
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/27#discussion_r3931796909" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

maybe use switch instead of using many if-else statements
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/27#discussion_r3931803878" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

'''suggestion
        while (!COMMAND_BYE.equals(command)) ``{``
'''
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/27#pullrequestreview-5110244635" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

Generally good. Some parameters could be more descriptive.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/60#discussion_r3920882905" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

MAX_TASKS not actually enforced. Will throw ArrayIndexOutOfBoundsException once 100 tasks have been added
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/60#discussion_r3920896330" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

'''suggestion
        return isDone ? "X" : " ";
'''
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/60#discussion_r3920920313" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

'''suggestion
    private String from;
    private String to;
'''
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/60#discussion_r3920934039" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

Scanner should ideally be closed.
try (Scanner in = new Scanner(System.in)) ``{``
    // ...
``}``
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/60#pullrequestreview-5097588599" expanded>
<div slot="header">

**15 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 6. LOU ..U YU `@lukelouyu` (13 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#discussion_r3920536583" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good to implement java doc
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#discussion_r3920542216" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

you can consider using the loop function instead of put a string for whole line. for example


 ``` 
private static String createHorizontalLine() ``{``
        StringBuilder horizontalLine = new StringBuilder();

       for (int i = 0; i < HORIZONTAL_LINE_LENGTH; i++) ``{``
            horizontalLine.append("_");
        ``}``

        return horizontalLine.toString();
    ``}`` 
```
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#discussion_r3920551170" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

recommend to use switch to enhance readibility
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#discussion_r3920556462" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

nice use of try catch
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#discussion_r3920583278" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

it is a bit redudant
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#discussion_r3920599872" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

I like how this long expression is wrapped at a readable boundary, with the continuation line indented consistently.

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#pullrequestreview-5097209989" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good job and there is no serious violation
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#discussion_r3920623132" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

You can create a function for this instead of doing string
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#discussion_r3920628078" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Could the root package be renamed from `seedu` to the project or group name, such as `slowbro`? The coding standard recommends using the group or project name as the root package for school projects.

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#discussion_r3920631058" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

extract this
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#discussion_r3920632306" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

too much if else look messy
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#discussion_r3920633270" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

extract this
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#pullrequestreview-5097302327" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good job. Just have avoid too much "if-else" 
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 7. IAN ..IAYI `@naieel04` (13 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/61#discussion_r3911365197" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

I like how stylish and creative this banner is 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/61#discussion_r3911369688" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Should the Constants be labelled with private static final keywords?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/61#discussion_r3911385708" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Should the @Override annotation be added here?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/61#discussion_r3911386545" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Should the @Override annotation be added here?

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/61#discussion_r3911413101" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

I like how you separated the greeting message , should it be extracted into a method on its own?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/61#pullrequestreview-5086352309" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good job!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#discussion_r3911227899" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Would it be better to format this in a single string using \s instead of hardcoded \n, for better code readability?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#discussion_r3911231063" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

I like that you remembered to close the scanner 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#discussion_r3911270380" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Would it be better to make the banner into a private static final (aka constant), to avoid method from re instantiating the banner string every time it is called?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#discussion_r3911288739" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Would it be better to use the method getTypeIcon() rather than hardcoding icon type?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#discussion_r3911294169" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

Would it be better to use method getStatusIcon() rather than hardcoding the [X] status

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#discussion_r3911304947" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

Should these regex expressions (bye,list) be extracted into constants too, to keep command parsing consistent?
 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#pullrequestreview-5086193898" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED

Nice job!
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 8. TIU ..YANG `@shengyang2010` (14 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#discussion_r3926160344" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

You are using a correct format!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#discussion_r3926177242" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

I like that u make the variable a plural form to show that its an array form.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#discussion_r3926325321" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Perhaps you can use Javadoc or block comments for API level instead
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#discussion_r3926343790" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Perhaps adding Javadoc comment above public types class would be a good idea
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#discussion_r3926367082" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Nice use of a blank line here! Readability is in place.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#pullrequestreview-5103905402" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good job overall. Keep up the good work!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3910835476" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Very neat! Keep it up!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3910850879" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

I like how there is spacing between the 2 liens of code.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3911966491" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Great that u did extractions
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3911999799" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

I like how to created a variable for a divider to make the main code readable. 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3912215822" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

I like the fact that u added comment on a method readers would not know what the method does
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3912329991" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

I like how you follow the naming conventions
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#pullrequestreview-5085702094" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#pullrequestreview-5085718301" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good job overall!
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 9. DARR..HONG `@Darren50` (13 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/58#discussion_r3920587854" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Would it improve readability to extract some of the command-handling branches into separate methods? This method is relatively long and currently handles several different responsibilities.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/58#discussion_r3920594174" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Could the boolean argument be replaced with more descriptive methods such as `markTask()` and `unmarkTask()`? At the call site, it is not immediately clear what true represents.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/58#discussion_r3920598020" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Could `parts` be given a more descriptive name, such as `descriptionAndDueDate`? That might make the purpose of the two resulting values clearer.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/58#discussion_r3920601904" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Would a name such as `dueDateTime` or `deadline` describe this field more clearly than `by`? The current name may require readers to inspect other code to understand what it stores.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/58#discussion_r3920604753" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Is this Javadoc necessary, given that `printGreeting` already clearly describes what the method does? Removing comments that repeat the code may reduce unnecessary clutter.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/58#pullrequestreview-5097265017" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#discussion_r3920508801" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Would it be better to place these classes in a named package? The Java coding standard says every class should belong to a package. I noticed this applies to the other Java files here too.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#discussion_r3920515611" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Is the `NumberFormat` import still needed? The code uses `NumberFormatException`, which is a different class imported automatically from java.lang.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#discussion_r3920517537" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Could a space be added before the opening brace, as in extends Task ``{``? I noticed the same spacing issue in several constructors and methods too.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#discussion_r3920519722" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Could this be formatted as ``}`` else if (input.startsWith("todo ")) ``{`` to follow the required K&R and conditional spacing style? The same pattern appears in the following branches.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#discussion_r3920529591" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

I also like that this array is named tasks as the coding standard recommends plural names for collections and this makes its purpose immediately clear.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#discussion_r3920534617" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

Nice to see method names such as `addTask` and `printTaskAdded` using verbs and lower camel case as required.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#pullrequestreview-5097180611" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 10. CHUA..IANG `@ChuaJx-NUS` (13 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3920706076" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Nice, main is short and delegates work to command-specific helper methods.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3920708736" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

scanner.nextLine() is used without checking hasNextLine(), so EOF without bye causes an exception.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3920753490" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

arguments is somewhat vague in markTask and unmarkTask; a name such as taskNumberInput would improve readability, since at the moment is the number for marking the task
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3920758689" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

LINE is understandable, but LINE_SEPARATOR would communicate its purpose more clearly.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3920763767" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

addDeadline and addEvent do not validate whether /by, /from, and /to exist. Malformed input can cause StringIndexOutOfBoundsException.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#pullrequestreview-5097394679" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good Lab
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#discussion_r3920565210" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Nice Error Cases Checker.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#discussion_r3920568259" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

For the whole If Statement is it better to do a case statement instead?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#discussion_r3920587600" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

if i add 101 task it will lead to ArrayIndexOutOfBoundsException
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#discussion_r3920592950" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Scanner.nextLine() is called inside while (true) without checking hasNextLine(), so EOF without bye causes NoSuchElementException.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#discussion_r3920600546" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

indexText is declared outside the try block although it is only used inside it. It should be declared in the smallest practical scope.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#discussion_r3920611729" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

Line 6 and 11, isDone is initialized in the constructor instead of at declaration. Prefer private boolean isDone = false;.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/101#pullrequestreview-5097240769" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good Job
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 11. LOW ..ONAS `@JonasLow` (14 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#discussion_r3920833492" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

The string constant is very similar to the class name. Consider renaming the name to something different like "by" to avoid repetitions.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#discussion_r3920853161" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good use of a private constructor to enforce the utility class pattern.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#discussion_r3921298100" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Similarly, these fields are very similar nomenclature as the class name. Consider changing the names to avoid replication. It will also allow easier key access (no need to type eventF then tab, can just type f and tab)
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#discussion_r3921315524" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

As mentioned in the Week 4 course materials, would it be better to use an enum for these delimiters? This would group related constants together and improve type safety when parsing commands.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#discussion_r3921338611" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Similarly, these fields are very similar nomenclature as the class name. Consider changing the names to avoid replication. It will also allow easier key access (no need to type eventF then tab, can just type f and tab)
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#discussion_r3921340434" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

As mentioned in the Week 4 course materials, would it be better to use an enum for these delimiters? This would group related constants together and improve type safety when parsing commands.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#pullrequestreview-5097535313" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#pullrequestreview-5098058125" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/69#discussion_r3920881147" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

This is a clear and well-organized help message. Would it be worth extracting these command strings into constants or an enum to make them easier to maintain and update?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/69#discussion_r3920904954" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

The Javadoc for getDetails() is clear and follows the style guide well.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/69#discussion_r3921353658" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

As mentioned in the Week 4 course materials, would it be better to use an enum for these delimiters? This would group related constants together and improve type safety when parsing commands.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/69#discussion_r3921375952" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

Excellent usage of a README file, provides a clear description of your project. I guess I should reflect on my own code and add an appropriate README file too....
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/69#pullrequestreview-5097586459" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/69#pullrequestreview-5098120025" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 12. KAUS..JESH `@rktheg` (13 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#discussion_r3916027035" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

It is good that the magic number 100 is declared using MAX_TASKS!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#discussion_r3916028955" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

"but > No tasks added yet." can be stored as a common output prefix as its repeated in several places.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#discussion_r3916034119" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Jaadocs are present throughout the file, the classes and methods are documented, which makes the purpose of this file clear.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#discussion_r3916035222" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

private might be better over here, as there is no other class which needs direct access to these properties
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#discussion_r3916036644" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

This is a good helper! Avoids repetition of logic elsewhere
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#pullrequestreview-5091741169" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

Reviewed for Java coding standard compliance. I left comments on good practices and possible style improvements.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/92#pullrequestreview-5091961487" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED

reviewed for java coding standard compliance. I left comments on good practices and possible style improvements.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/99#discussion_r3915982765" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Good use of named constants like MAX_TASKS, DEADLINE_SEPARATOR, EVENT_FROM_SEPARATOR, and EVENT_TO_SEPARATOR. Avoids magic literals and makes code more readable!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/99#discussion_r3915988077" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

printTaskAdded() is a good helper method because it avoids repeating the same confirmation for todo, deadline, and event.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/99#discussion_r3915999283" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

The field names from and to are clear and match the event command format, so the code is easy to connect to user input.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/99#discussion_r3916006522" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

This method keeps the task display format inside the Task class instead of repeating it elsewhere. Good implementation!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/99#discussion_r3916014238" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

unmarkAsDone() sounds a bit awkward because “unmark as done” can be confusing. A name like markAsNotDone() might be better. But just minor nitpick.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/99#pullrequestreview-5091908107" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED

Reviewed for code quality, focusing on naming and readability. 
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 13. LIM .. SIN `@wunicorn21` (12 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/52#discussion_r3911478929" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

good addition to have to not allow unneccessary pushes by AI
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/52#discussion_r3911503015" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

UI (all capitalise) might look better compared to the ui (all lowercase) to differentiate them more as well
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/52#discussion_r3911510824" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

nice that the method is really clear what it is (ui -&gt; show)
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/52#discussion_r3911519366" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

might want to do this in multjple steps for readibility
ig do the taskId assignment and TASKS.[methods] outside of the condition check
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/52#discussion_r3911558543" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

can possible consolidate the methods together (unmark and mark appear similar, cna use in  if-else look or something
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/52#pullrequestreview-5086481671" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

overall looks good. just some edits to make it more readible
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#discussion_r3911583917" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

might want to indent better do wanpo can be seen whne viewing the file
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#discussion_r3911585311" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

space after () (similar for below--will not comment)
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#discussion_r3911594451" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

missing a lot of spaces between the brackets/ text etc --> add to increase readibility
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#discussion_r3911603134" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

might not be very good if eg input is line blablabla mark ate apples then might accidetnally mark
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#discussion_r3911605496" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

remove the duke since not needed anymore
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#pullrequestreview-5086607253" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED

overall ok but the spaces are missing for the texts (between brackets and texts) and some unneccesary texts remains
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 14. XAND.. LIM `@Xandurs` (12 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/35#discussion_r3920865951" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

No class header: Write descriptive header comments for all public classes/methods.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/35#discussion_r3920882528" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Why are some constants set as public ; coding standards: "Associated constants should have a common prefix."
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/35#discussion_r3920888612" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

runCommand runs a loop over many commands until bye — runCommandLoop or runCommands fits the "plural form for collections" 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/35#discussion_r3920890519" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

processTask processes a command, not a task; three of its six branches don't touch a task at all. processCommand would be accurate.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/35#discussion_r3920895528" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

good work with having no magic numbers. Pulling 5, 9 and 6 out into named constants is exactly right, and the values are correct ("todo ", "deadline ", "event ").
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/35#pullrequestreview-5097570561" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

Nice work — the structure here is genuinely good. main is four lines with everything delegated to short, single-purpose methods, there are no magic numbers (TODO_LEN, DEADLINE_LEN, EVENT_LEN instead of bare 5/9/6), wrapped lines are correctly indented 8 spaces, every conditional is braced even when single-statement, and parseTaskNumber already guards against bad input, which isn't required until Level-5.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/39#discussion_r3921106382" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

On line 55 (if (command.equals("geeked"))) — easter-egg commands are also stored as tasks

This block sits after the main if / else if chain rather than inside it, so geeked first falls into the else if (!command.isEmpty()) branch on line 44 and gets added to the task list, and only then prints the easter egg. Typing geeked then list shows geeked as a task. Moving these two into the main chain as extra else if branches would fix it and keep all command handling in one place.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/39#discussion_r3921113106" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Line 50 and 51 both print the command, so adding a task echoes it twice. The first one looks like a leftover from the Level-1 echo feature.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/39#discussion_r3921123199" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

On line 65 (printTasks) — Task[] tasks, int numberOfTasks is threaded through everything

tasks and numberOfTasks are declared as locals in run() and then passed to every method, so all four helpers carry the same two parameters.Making them fields of the class — or wrapping them in a small TaskList — would drop two parameters from every signature and remove the risk of a stale numberOfTasks being passed in.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/39#discussion_r3921126576" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

worth noting the same magic number appears four times across the PR (5 for mark , 7 for unmark , in both files), so a named constant pays off more than it first looks.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/39#discussion_r3921129392" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

DIVIDER is printed once at the top and bottom of the loop rather than inside every helper so that's a nice consistent choice that keeps the helpers focused.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/39#pullrequestreview-5097835232" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED

. Solid foundations here — the code is in a package, the class and even the private methods have Javadoc, run() delegates to focused helpers rather than doing everything inline, the divider is printed once per loop iteration instead of inside every helper, and NumberFormatException is already caught with a helpful message. Naming is clear throughout (numberOfTasks, taskNumber, no stray single letters).

The main thing holding it back is duplication. Nga and NgaEnglish are the same 118-line class twice, differing only in the wording of the output — so every future change has to be made in two places. Within each file, markTask and unmarkTask are also near-identical, which means that block exists four times across the PR. Extracting the message strings into constants and merging the mark/unmark logic would cut the file count and the method count without changing behaviour.

Additonally, i also like how you have added comments. Nice to see Javadoc on the private methods too — it isn't required by the standard, which only asks for header comments on public classes and methods. The phrasing is right as well: every one starts with an action verb in third person ("Marks…", "Prints…", "Returns the chatbot greeting."), which is exactly the style the standard asks for.
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 15. LIM ..JING `@LimZiJing` (12 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#discussion_r3910840560" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Should this be extracted out into a `Ui` class so that `SamSquare` only has single responsibility?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#discussion_r3925835232" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good practice of declaring `private static final String` for the commands so that there are no magic strings!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#discussion_r3925863356" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Perhaps you can extract the literals `bye` and `list` to  ` private static final String` like for the other commands?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#discussion_r3925877628" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Should this be converted to an equivalent `switch` statement for better readability?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#discussion_r3925927146" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Would it be better to extract methods managing the task array (e.g., `addEvent`, `listTasks`, `markTask`) into a dedicated `TaskList` or `TaskManager` class? That can separate the list management logic so that SamSquare.java can focus on the main program flow.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/70#pullrequestreview-5085707139" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/84#discussion_r3910815223" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Should `separator` and `banner` be a `private static final` constant variable since their values never change?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/84#discussion_r3925750109" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Nice adherence to K&R/Egyptian style brackets especially the loops
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/84#discussion_r3925776785" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Great line-wrapping for the long expression that makes the condition clear and readable!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/84#discussion_r3925799986" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

I like how you have the correct array bracket placement next to the variable type and how you remembered to use plural form for the variable name
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/84#discussion_r3925816007" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

Should you maybe extract the string literals into `public static final string` to avoid magic strings?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/84#pullrequestreview-5085681128" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 16. TRUO..HUNG `@vanitasluna` (12 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/12#discussion_r3910825515" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Class-scope variable should have a sufficiently descriptive name. Can dueDate be a better name ?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/12#discussion_r3910832907" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Class-scope variable should have a sufficiently descriptive name. Can startDate & endDate be better names ?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/12#discussion_r3910839407" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Nice to see you splitted it into different cases.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/12#discussion_r3910850249" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Nice to see you override the toString method for a better way to print out details
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/12#discussion_r3910852317" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

I like the way you make it as a constant
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/12#pullrequestreview-5085692055" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3921539235" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

I like the way you use Javadoc comments to clearly explain the purpose and behaviour of each public method. It makes the code easier to understand and follows the coding conventions well.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3921550884" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

I think the main() method could be made more readable by extracting some of the command-handling logic into separate methods. This would reduce the amount of code in main() and make each method more focused.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3921570910" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

I think this could be made slightly clearer by storing the newly created task in a variable before adding it to the array, rather than accessing it again using taskCount - 1.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3921575561" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

I like that the field name by is concise, but a more descriptive name such as deadline or dueDate could make its purpose clearer to readers.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3921578113" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

I like the way you extend Task and reuse super(description) instead of duplicating the initialization logic. This keeps the code concise and avoids unnecessary duplication.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#pullrequestreview-5098341918" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 17. MUN .. HAO `@Rd-7r` (13 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3905957604" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

perhaps a more identifiable variable name for both index and idx?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3906006566" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

I like the fact that your code is nicely spaced apart, it makes it easier to read
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3906036369" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

I suggest splitting this method up to improve readability
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#pullrequestreview-5080263267" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#discussion_r3905623919" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Perhaps a more suitable variable name for ``{``parts``}``?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#discussion_r3905738505" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

I like how you keep frequently used strings as a constant
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#discussion_r3905761484" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

I'm not sure how I feel about your choice of deep nesting
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#discussion_r3905842451" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

I like your clear commenting 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#pullrequestreview-5079873801" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/83#discussion_r3910296256" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

did you intend to make this variable a final?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/83#discussion_r3910300479" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

nice work on the commenting
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/83#discussion_r3910306271" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

perhaps a more descriptive name for ``{``parts``}``?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/83#pullrequestreview-5085115211" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 18. JIAN..SIYU `@irisiyuj` (12 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/95#discussion_r3911538595" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Agree with @holsoma , should be showWelcomeBanner()
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/95#discussion_r3911582500" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

It's better to delete the comment
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/95#discussion_r3911597911" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

It's better to delete the comment if no longer needed
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/95#discussion_r3911610304" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Code is clean and follows the standard well. Nice work
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/95#discussion_r3911618272" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Code is clean and follows the standard well.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/95#pullrequestreview-5086553516" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall good
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/96#discussion_r3911707340" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

follow the if-else class form well, good job
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/96#discussion_r3911738109" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Good naming and readability
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/96#discussion_r3911741011" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Naming is consistent and meaningful
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/96#discussion_r3911750123" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

the code reads cleanly, good job
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/96#discussion_r3911753827" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

Readability is solid 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/96#pullrequestreview-5086752319" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED

good job
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 19. ANG ..RYAN `@AngBryan` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/7#discussion_r3920897225" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Maybe a good idea to follow predicate style such as isExit?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/7#discussion_r3920989844" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

I think this may look too much like deep nesting?

https://nus-cs2113-ay2627-s1.github.io/website/se-book-adapted/chapters/codeQuality.html#avoid-deep-nesting

Maybe can extract the 2nd try block into another method?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/7#discussion_r3921015295" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

I like the use of SCREAMING_SNAKE_CASE within the enum class
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/7#discussion_r3921298469" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

I really like the abstraction of each command into their own methods and they are further abstracted into its own dedicated class. Well done!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/7#pullrequestreview-5097605521" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Commenting purely based only on issues related to the coding standard.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/15#discussion_r3925893286" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

The try and if statements seem to form an arrowhead style deep nesting. Maybe consider extracting into methods?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/15#discussion_r3925953710" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Maybe for mark and unmark you could employ DRY (Don't Repeat Yourself) and SLAP (Single Level of Abstraction Principle) to extract both into a helper method since both mark and unmark does something quite similar, only differs by the method when calling the task class and print message.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/15#discussion_r3925988411" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Great that you avoided Magic Numbers for limits
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/15#discussion_r3926010027" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

For this maybe can consider making the happy path prominent as well 

https://nus-cs2113-ay2627-s1.github.io/website/schedule/week4/topics.html#implementation-code-quality-readability-advanced-make-the-happy-path-prominent


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/15#discussion_r3926041695" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Good use of DRY (Don't Repeat Yourself)!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/15#pullrequestreview-5103583818" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED

I tried to comment based on the coding quality guidelines. Very good job, keep up the good work!
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 20. AMIR..FAIZ `@Chomus-ai` (12 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3910772427" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Can you apply SLAP principles to this part of the code instead of nesting? 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3910794696" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Appropriate naming conventions applied
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3910807338" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Correct formatting for package importing
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3910813302" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Clear and concise naming conventions
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#pullrequestreview-5085635904" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

PR Review 2 for Week 4
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3910700106" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Can you combine these prints into a single line?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3910710088" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Can these also be combined into a single line for clarity?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3910716488" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Spacing should be kept consistent throughout the code.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3910724274" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Good application of naming conventions 👍 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3910748015" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Can these prints be neatened into a single line?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#pullrequestreview-5085559797" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#pullrequestreview-5085569449" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED

First PR review for Week 4
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 21. NEO ..YDEN `@nkyjStar` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3911150424" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Perhaps you could extract the object array since it could act as a class attribute?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3911161326" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Perhaps you could consider using .equalsIgnoreCase()?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3911168494" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Did you intend to add 2 newlines here?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3911182853" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Since scanner gets the entire line instead of a single, perhaps you "nextLine" would be a better variable name? 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3911221939" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

The spacing convention seems rather inconsistent (see Line 39). Perhaps you could consider use of a formatter?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#pullrequestreview-5086094093" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/64#discussion_r3911328251" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

I like how you used a constant variable for the magic number. Perhaps you could consider defining the value of MAX_TASKS in the class constructor? For example,

public Kento(maxTask=100) ``{``
  this.MAX_TASKS = maxTask
``}``
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/64#discussion_r3911402591" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Should you use a constant String variable for the page lines?

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/64#discussion_r3911411097" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

if the cases are going to be fixed to magic literals, perhaps you could consider using an enum for the commands?

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/64#discussion_r3912023616" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Did you miss printing of the task icon here? As the Kento class is quite bloated, perhaps you consider extracting printing of the String to another class, say the Task class, instead.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/64#pullrequestreview-5086310408" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 22. KANG..YANG `@KKYTester` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/66#discussion_r3911452801" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good work listing making all these constants and putting them in an easy to access place so that one can easily edit things like command names or making the separator longer.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/66#discussion_r3911546332" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good work no coding standard violations in this file
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/66#discussion_r3911547795" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Good work, no common coding standards violations in this file
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/66#discussion_r3911551185" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Good work no coding standard violations in this file as well
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/66#discussion_r3911555819" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

This file looks good on coding standards too
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/66#discussion_r3911560403" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Good coding standard adherence here too
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/66#pullrequestreview-5086451790" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#discussion_r3911617438" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Agreed
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#discussion_r3911626378" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Might want to put all the commands as final string COMMAND_(some name) near the top of the file. This way we understand that the string literals like "bye" and "list" are commands and different from your other string literals. Also this lets you easily change any commands to a new string literal whenever needed
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#discussion_r3911648864" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

This file itself could be broken down into a few more classes to enhance readability as it is rather long right now and could affect readability.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#pullrequestreview-5086646597" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 23. BHAO..NUSH `@SwaggyDaddy67` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/27#discussion_r3920910497" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

This doesn't just return a stored field, it derives the icon from `isDone`. Since it's not a plain getter, would a short header comment here be worth adding, to match `markDone`/`markNotDone`?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/27#discussion_r3921216944" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

I had to open `setDone`'s signature to figure out what `true` meant here. Would a trailing comment like `// mark as done` make the call sites easier to follow without needing to check?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/27#discussion_r3921228180" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

I like how this wraps, breaking before each `&&` and indenting the continuation lines 8 spaces past the parent line matches the standard's wrapping rule exactly. Makes the multi-line condition easy to scan even with three conditions.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/27#discussion_r3922131004" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

I noticed main() has four distinct steps, setup, greeting, the loop, and exit, all running together without any blank lines between them. Since main() is usually the first thing anyone reads, would grouping these into separate blocks make it easier to scan at a glance?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/27#pullrequestreview-5097620331" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/38#discussion_r3922322430" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

main() handles setup, the banner, reading input, and all four commands (list, mark, unmark, add) in one method, it's a lot to follow in one pass. The readability guidelines mention that methods over around 30 lines start holding too much for a reader to process at once. Would pulling the list/mark/unmark/add logic out into their own methods make this easier to scan?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/38#discussion_r3922329976" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

I noticed the array size 100 is a bare number here. The readability guidelines mention replacing unexplained numeric literals with a named constant, would something like MAX_TASKS = 100 make it clearer what this number represents to someone reading just this line on its own?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/38#discussion_r3922344990" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

I noticed this method is named markAsUndone, but its own doc comment above says "not done yet", and the message printed when it's called also says "not done". Would markAsNotDone match the wording used everywhere else, and pair a bit more naturally with markAsDone?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/38#discussion_r3922383931" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

This whole block, lines 35 to 72, is where the entire chatbot's behavior lives. Reading input, and handling list, mark, unmark, and add, all inline inside main. It's essentially the whole application in one contiguous stretch. Would splitting this into one method per command make each piece easier to read and test on its own?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/38#discussion_r3922416924" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

I like that tasks, taskCount, and taskIndex all follow the singular versus plural naming distinction correctly. The array is plural, the count and the index are singular. It makes it easy to tell at a glance whether something refers to the whole list or a single item.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/38#pullrequestreview-5099275181" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 24. CHAN..HENG `@chancheese` (20 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#discussion_r3911642028" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

There is no validation here before using the number. If someone types mark 0, taskIndex is -1 which is accessing out of bounds in tasks[-1].

Worth wrapping in a try/catch or checking taskIndex is within [0, taskCount) before using it.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#discussion_r3911658235" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Also note the typo in your print statement " Nice work ... accomplished!**:**"
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#discussion_r3911686001" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Command parsing, task storage, and printing are all  in main(). It works for now, but once you add validation for the bugs above, this method is going to get long fast. 

Worth thinking about splitting into something like Parser (interpret the command string) and TaskList
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#discussion_r3911691465" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Good Javadoc coverage here, every public method has a clear summary and the class-level doc explains its purpose. Keep it up as Deadline/Event subclasses get added later.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#discussion_r3911715117" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Similarly, tasks is fixed at MAX_TASKS = 100. Once taskCount hits 100, next task added will crash. 


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#pullrequestreview-5086675044" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#pullrequestreview-5086693737" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#pullrequestreview-5086726652" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#pullrequestreview-5086732650" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#pullrequestreview-5086761868" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#pullrequestreview-5086772121" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** CHANGES_REQUESTED

Nice work getting mark/unmark and the task list working, and the Javadocs are clear.  
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#discussion_r3911176480" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

Mismatch, still says Run Duke.main(), update
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#discussion_r3911203233" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

Remember to also to close the scanner object after creating it
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#discussion_r3911209318" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

when user mark or unmark without int, program crashes
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#discussion_r3911214372" expanded>
<div slot="header">

**15 :fas-comment:**
</div>

remember to include javadoc comments for at least half of your public methods
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#pullrequestreview-5086127115" expanded>
<div slot="header">

**16 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#pullrequestreview-5086164278" expanded>
<div slot="header">

**17 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#pullrequestreview-5086172681" expanded>
<div slot="header">

**18 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#pullrequestreview-5086178657" expanded>
<div slot="header">

**19 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/97#pullrequestreview-5086180208" expanded>
<div slot="header">

**20 :fas-comment:**
</div>

**Review Status:** CHANGES_REQUESTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 25. LEE .. TZE `@YamYamui` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/11#discussion_r3911197095" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Cool ascii art 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/11#discussion_r3911200315" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Please fix inconsistent identifier names and a probable typo:

In the method signature public static void botSay(String msg, boolean identOnly) rename the parameter identOnly → indentOnly (it looks like a typo and is misleading because the constant is PREFIX_INDENT).
In the unmark case rename int unmarkno → int unmarkNo and update every use (unmarkno → unmarkNo) to follow lowerCamelCase.
Keeping identifier naming consistent (and avoiding typos in names) makes code clearer and prevents subtle bugs when searching/renaming.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/11#discussion_r3911202182" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

nice constants to pull out!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/11#discussion_r3911205422" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

nice use of oop and inheritance

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/11#discussion_r3911208916" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

good use of function overriding polymorphism
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/11#pullrequestreview-5086155641" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911219707" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

3 increments in 1 commit is might be too many changes for 1 commit
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911222789" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

nice use of override and using polymorphism

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911224107" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

ascii art looks greate!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911229992" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

great use of cammel case for attributes
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#pullrequestreview-5086184738" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 26. WILL..N YU `@WillChin484848` (13 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3910817874" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

good spacing for readability
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3910822591" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

good comments to show what needs to be done
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3910828883" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

should probably comment what this does, in is not a specific name
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3910844605" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

The comments only say the level it was made instead of what it does. Good if you are the creator, but would be better if it actually stated what that porion of the code does for outsiders to better understand
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#pullrequestreview-5085683775" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#pullrequestreview-5085727911" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

Willchin484848
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/50#discussion_r3925672966" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Good comments to tell us what lines of code are meant to do
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/50#discussion_r3925688013" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

An empty input would currently be added as a task. Would it be better to check that the task description isn't empty before adding it?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/50#discussion_r3925699283" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

good spacing to make every line of code readable
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/50#discussion_r3925715739" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

There doesn't seem to be a check for when the task list reaches MAX_TASKS. Could adding more tasks beyiond that cause an unforseen problem?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/50#discussion_r3925746834" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

Could invalid input such as mark abc cause a unforseen issues here?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/50#pullrequestreview-5103315828" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/50#pullrequestreview-5103333954" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 27. LEE ..LING `@peilingggg` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/32#discussion_r3911858063" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

good use of named constants to improve readability
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/32#discussion_r3911866418" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

good use of spaces to enhance the logical structure of the code
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/32#discussion_r3911872282" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

try to avoid long and complicated expressions
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/32#discussion_r3911911626" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

this line could use a higher level of abstraction to match the rest of the code in the block
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/32#pullrequestreview-5086929411" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#discussion_r3911760439" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

if-else statements are in Egyptian style, which is good
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#discussion_r3911776731" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

boolean variables are named properly
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#discussion_r3911797258" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

try-catch statements are in the correct form
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#discussion_r3911804538" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

classes are imported explicitly, good
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#discussion_r3911825079" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

format for comments is good
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/40#pullrequestreview-5086817504" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 28. ERNE.. WEE `@ernestgoh-god` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/19#discussion_r3920524204" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

I like how you cleanly set up the constants such as `BANNER`, `DIVIDER`, `MAX_TASKS`, and the JavaDocs
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/19#discussion_r3920526675" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Should this command execution block be extracted out into a separate method like `executeCommand(String command)` to improve SLAP?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/19#discussion_r3920536232" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Any reason why you did it this way instead of placing a single `DIVIDER` print statement before and after the `switch` block? 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/19#discussion_r3920537108" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

I also like how you extracted the marking logic into its own setMark() method cleanly
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/19#discussion_r3920561349" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Perhaps a more intuitive user experience here would be to display `i + 1` in the list, and use `index - 1` in `setMark` so the user interacts using standard 1-based numbering?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/19#pullrequestreview-5097196574" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/107#discussion_r3920590423" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

I like how incredibly clean the main method is. By extracting the setup and loop logic into `printWelcomeMessage()`, `runCommandLoop()`, and `printGoodbyeMessage()`
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/107#discussion_r3920593913" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

I also like how you pulled the magic string "bye" out into the `EXIT_COMMAND` constant
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/107#discussion_r3920598973" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Should this variable be renamed to something like rawInput or userInput? 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/107#discussion_r3920605025" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

I like how all your methods use strong, clear verb phrases like `printWelcomeMessage`, `runCommandLoop`, and your classes use distinct noun phrases like `CommandHandler`, `TaskList`
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/107#pullrequestreview-5097267690" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 29. LOK ..IONG `@Lokwx` (15 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/2#discussion_r3920866909" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good job on using capital letters for constants. The naming of the variables are clear. 👍 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/2#discussion_r3920891329" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Maybe you could separate these print functions into another class and then call the class with the function.
e.g Echo.displayTaskAdded().

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/2#discussion_r3920903797" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Good job on making the functions readable. You could separate the the updateTaskStatus() function into the Task class instead👍 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/2#discussion_r3920954314" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

You could separate this function into for e.g Task.markAsDone() within the Task class
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/2#pullrequestreview-5097571524" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/2#pullrequestreview-5097599270" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/2#pullrequestreview-5097612485" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/2#pullrequestreview-5097671554" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/2#pullrequestreview-5097673766" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good job  👍 
Good use of capital letters for constants
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/39#discussion_r3920821731" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Maybe you could separate this section of the code into a function e.g ngaBye() 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/39#discussion_r3920828496" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

Constants are in capital letters, good job. 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/39#discussion_r3920839909" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

You could put these print commands into a different class, e.g Echo. This can help to improve the readability of the code.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/39#discussion_r3920847320" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

You could change the "5" in the command.substring(5) to a constant variable e.g "mark".length . This would help if you are ever editing the starting command. 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/39#discussion_r3920854151" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

You could put this another class e.g Echo class to split the output commands from this class
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/39#pullrequestreview-5097522578" expanded>
<div slot="header">

**15 :fas-comment:**
</div>

**Review Status:** COMMENTED

Looks good 👍 
Good job my guy
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 30. LEE ..STIN `@oilybikechain` (12 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911118332" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

if else should be written like this
if (condition) ``{``
    statements;
``}`` else if (condition) ``{``
    statements;
``}`` else ``{``
    statements;
``}``

The ``{````}`` is off
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911124576" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Javadoc comments should have the following form

/**
 * Returns lateral location of the specified position.
 * If the position is unset, NaN is returned.
 *
 * @param x X coordinate of position.
 * @param y Y coordinate of position.
 * @param zone Zone of position.
 * @return Lateral location.
 * @throws IllegalArgumentException If zone is &lt;= 0.
 */
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911126982" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Javadoc comments should have the following form

/**

    Returns lateral location of the specified position.
    If the position is unset, NaN is returned.
    @PARAM x X coordinate of position.
    @PARAM y Y coordinate of position.
    @PARAM zone Zone of position.
    @return Lateral location.
    @throws IllegalArgumentException If zone is &lt;= 0.
    */
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911138566" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

avoid unnecessary line spaces
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911163085" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Nice naming on isDone
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911165258" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

nice naming on isDone
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911167557" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Avoid using turnary operator, not very readable
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911172063" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

why randomly -1 on index
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911175423" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Should avoid 100 magic literal
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#pullrequestreview-5086052379" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#pullrequestreview-5086109795" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#pullrequestreview-5086112345" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 31. NGUY..KHOA `@Lmaokx` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3911279183" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

SCREAMING_SNAKE_CASE is reserved exclusively for class-level constants
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3911287592" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

100 is magic number. Chànge it to some variable.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3911291613" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

easy to read variable and string name. Nice
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3911294077" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

A bit of complex line.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3911300591" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Nice change so the line is not too long.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#pullrequestreview-5086251459" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/32#discussion_r3910823541" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Nice banner
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/32#discussion_r3910837469" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

good use of abstract
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/32#discussion_r3910840655" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

good pratice on naming
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/32#discussion_r3910842970" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Can comment on the class definition instead
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/32#pullrequestreview-5085690101" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 32. MADH..NNYA `@anannya-mk` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/3#discussion_r3910798638" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

I noticed "/by" appears twice here — once in indexOf("/by") and again in "/by".length() — and the same pattern for /from and /to below. Was that an intentional choice, or would it be cleaner to pull these into a named constant, such as BY_DELIM? Might just make it a little more obvious that the two usages need to stay in sync!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/3#discussion_r3910812081" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Access modifiers on size(), isFull(), get()
These methods are package-private, while the equivalent-feeling methods in Task.java (getStatusIcon(), getTag()) are public. Was that a deliberate split (e.g. TaskList staying internal)? Might be worth a quick look to make sure the visibility choices are consistent!!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/3#discussion_r3910882614" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Any reason for skipping the import statements? It makes the declarations a bit harder to read, and it's inconsistent with how every other type in the codebase is referenced.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/3#discussion_r3910901491" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

I like how cleanly this separates "read" (InputReader), "sanitize" (Parser), and "act" (Processor) into their own classes! It makes it very easy to trust that by the time Processor.process runs, words[0] is always canonical. Also, nice refactor from the nested Nia.java described in designer_log.txt.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/3#discussion_r3910941524" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

I really like how consistently this PR uses Javadoc-style comments to explain why a class/method exists (e.g., Parser's class comment, TaskList's constructor comment)!! It made tracing the intended contract between Parser and Processor way easier than it usually is for a first read-through. Nice work keeping that habit up as the codebase grows.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/3#pullrequestreview-5085663678" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3911006876" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Should this be extracted out into a small printDivider()/printWrapped(String message) helper? Right now every branch (bye/list/mark/unmark/todo/deadline/event) repeats the same three-line "divider, message, divider" pattern; pulling it into one method would mean a formatting change only needs to happen in one place, should it need to be done.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3911024433" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Looks like it was meant as an instruction for you to follow, not something to commit- did this get left in by accident? Might want to remove it now that the title's already been updated to "Cole".
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3911033984" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Might be worth adding comments to each class/method to explain what their function is to improve readability.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3911054968" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Would a semicolon or comma between the two fields — like " (from: " + from + "; to: " + to + ")"  be safer and match the clean single-field style Deadline already uses? This may print the wrong output if there's any mismatch in user input.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#pullrequestreview-5085906798" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall I think your code's really clean and easy to follow — the Task/Todo/Deadline/Event inheritance is straightforward and each toString() builds nicely on super.toString() instead of repeating itself. Left a few comments above, mostly just extraction/naming nitpicks;  nothing major, just things worth a look before this scales up with more commands. Nice work!
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 33. GARG..AMIT `@SanchitGarg08` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/49#discussion_r3911576338" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Naming: `COMMAND_MARK` / `COMMAND_UNMARK` actually hold command *prefixes* with a trailing
space, not the commands themselves, the name promises something you can `.equals()` against,
but you can't.

The trailing space also causes a bug: typing `mark` on its own doesn't start with `"mark "`,
so it falls through to the add branch and creates a task literally named "mark".
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/49#discussion_r3911578742" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

'main()' mixes four levels of abstraction, printing the banner, running
the input loop, dispatching commands, and doing the low-level string building for output.
Extracting 'printGreeting()', 'listTasks(tasks, taskCount)' and 'addTask(...)' would let
'main()' read as a summary of what the program does rather than how it does it.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/49#discussion_r3911580396" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Readability: every other branch in this chain dispatches on *what the user typed*, but this
one dispatches on *capacity*, so the reader has to decode the body to figure out that this is
the "add a task" case. 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/49#discussion_r3911582820" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Duplication: this hardcodes `[X]` (and `[ ]` on line 83), while `list` on line 49 builds the
same display from `getStatusIcon()`. That's two representations of one thing, they'll
silently drift the first time the icon changes. Consider giving `Task` a `toString()` that
returns `[X] read book` and using it in both places.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/49#pullrequestreview-5086598407" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/76#discussion_r3911542952" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

As per the Coding standard: "Put every class in a package". no class should be in the default package. `Alpha` (and `Task`) need a package declaration, e.g. `package alpha;`, with the files moved into a matching `src/main/java/alpha/` folder.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/76#discussion_r3911548062" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

The banner (L23) and greeting (L24) print with no leading indent, but every other message is hard-coded with 5 leading spaces and DIVIDER in 4. Consider a single `printMessage(String)` helper that owns the indentation, so layout isn't mixed into the message content.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/76#discussion_r3911550215" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

`main()` is doing a lot: banner, input loop, command dispatch, add-task logic, and the capacity message. The rest of the file is decomposed nicely, extracting `printGreeting()`, `printExit()`, `listTasks()` and `addTask()` would match that.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/76#discussion_r3911554479" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Redundant parentheses around the ternary — `return isDone ? "X" : " ";` is enough.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/76#discussion_r3911556456" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

`getDescription()` is never called anywhere in this PR, and `toString()` (L59) reads the `description` field directly instead of going through it. Would be better to Either use the getter or drop the method.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/76#pullrequestreview-5086558648" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 34. ZHEN..TING `@zackyesten` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#discussion_r3913400535" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

The class name slay_69 does not clearly describe the class's responsibility. Could it be renamed to a descriptive PascalCase noun, such as SlayChatbot?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#discussion_r3913403284" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Nice use of a named constant for the task capacity. MAX_TASKS makes the purpose of 100 immediately clear.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#discussion_r3913413753" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Good job checking that taskIndex is within the stored task range before accessing the arrays. This makes the command handling safer and easier to understand.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#discussion_r3913419326" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

main currently handles input, command parsing, task updates, and output. Could some of these responsibilities be extracted into helper methods to make the control flow easier to read?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#pullrequestreview-5088756687" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/49#discussion_r3910239485" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

The class name MyBFF contains an all-uppercase acronym. The coding standard says acronyms should not remain uppercase when used as part of a name. Would MyBff be more consistent with that rule?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/49#discussion_r3910253101" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Nice to see that this wrapped expression breaks before the + operator and uses continuation indentation, following the line-wrapping rules.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/49#discussion_r3910256336" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

markAsDone is a boolean parameter, but its name reads like an action. Could it be renamed to sound like a boolean condition, such as shouldMarkAsDone?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/49#discussion_r3910264158" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

The prescribed Javadoc format places /**, the summary, and */ on separate lines. Could this one-line Javadoc be expanded? The same applies to markAsNotDone below.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/49#discussion_r3910280875" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Good to see that this public class has a descriptive Javadoc header, as required by the coding standard.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/49#pullrequestreview-5085051864" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 35. WEN ..G-JU `@lulu-wen` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3910824350" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Should this be `tasks`? The standard asks for plural names on collections.

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3910835460" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Would a short Javadoc on this class help? Something like a one-line
summary of what Funky does would give the next reader a starting point.

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3910858503" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

I like the naming here: `markAsDone` and `isDone` read exactly the way the standard suggests.

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3910871387" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Was this committed by accident? Looks like IntelliJ's default new-project scaffold.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#pullrequestreview-5085690905" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/51#discussion_r3911123741" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

What does the `5` refer to? Took me a moment to see it's the length of "mark ".
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/51#discussion_r3911126550" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Would some of this move into helper methods? main runs about 67 lines and mixes banner, parsing, and printing.

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/51#discussion_r3911128286" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Would a named constant work for `100`? It would say why that's the limit.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/51#discussion_r3911130955" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Would `description` fit better? The Javadoc calls it a description, so `body` had me looking twice.

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/51#discussion_r3911134518" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Perhaps `printDivider()`? `printLine` left me unsure which line it meant.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/51#pullrequestreview-5086059261" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 36. CHAN.. RAY `@czfray` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/6#discussion_r3910262956" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

input.substring is done on the first line of every command. Is there a way to preprocess the string in processCommand for once instead of doing it every time for every command?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/6#discussion_r3910282657" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Could all the task listing matter be consolidated into one class so Aigis.java looks cleaner?

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/6#discussion_r3910294554" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

I like how you make this clean and easily understandable. For all the "if input.startsWith", it will be even cleaner to put all these into a switch statement?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/6#discussion_r3910308516" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

I like how the code is easily understandable in your project.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/6#pullrequestreview-5085076931" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

The code is very solid!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3910317089" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Who is duke?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3910326592" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Is there anyway you could do indentation in a way where it you don't have to manually add tabs or space every time you print? Maybe some concatenations?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3910333100" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Is it possible to extract commands out of main function so it looks more cleaner? Looks very nested right now.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3910341377" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

parseInt can fail. You might need to use some try catch exception.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#discussion_r3910347973" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Is it more convenient for later use if you combine these two function into one? 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/71#pullrequestreview-5085139811" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED

The code is very easily readable, though it can be cleaner.
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 37. LOH ..AMOS `@holsoma` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#discussion_r3911149800" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

could 100 be extracted into a named constant such as MAX_TASKS? This would avoid a magic number and make the purpose of the array size clearer.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#discussion_r3911155849" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

could we avoid the magic numbers 5 and 7 here by using named constants directly? that would also make the comment unnecessary.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#discussion_r3911168480" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

would it be better to extract command strings such as "list", "mark ", and "unmark " into named constants? this can make command-related string literals easier to identify and maintain.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#discussion_r3911182261" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

is the explicit `this.isDone = false` needed here? boolean instance fields are initialised to false by default.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#pullrequestreview-5086093194" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

overall, the code is clear and well structured. i only have a few minor coding-standard suggestions, mainly around avoiding magic numbers/strings and removing redundant initialisation. good work!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/95#discussion_r3911348122" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

could the banner be extracted into a static final constant BANNER, similar to DIVIDER, since its value does not change?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/95#discussion_r3911355185" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

could idx be renamed to index or taskIndex? avoiding very short abbreviations can make the parameter's meaning more immediately clear to the reader.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/95#discussion_r3911360145" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

would displayWelcomeBanner be more consistent with the other UI method names such as displayLine, displayList, and displayGoodbye?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/95#discussion_r3911371395" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

could the commented-out code be removed if it is no longer needed? the previous implementation can still be recovered from version control if necessary.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/95#discussion_r3911376144" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

commented code can be removed if it is no longer needed.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/95#pullrequestreview-5086333076" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED

overall, the code is well structured and easy to follow. review mainly focused on readability, particularly using clear and consistent naming and keeping the code easy to understand at a glance. the suggestions are mostly minor improvements, good job!
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 38. CAO ..YUAN `@littlecrawler` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#discussion_r3911557043" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good Readability for this code.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#discussion_r3911567413" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

This piece of code avoids deep nesting, well done.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#discussion_r3911576092" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

This is good for avoiding magic numbers.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#discussion_r3911600209" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

This makes the code more obvious to read.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#discussion_r3911632652" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

This is a good header comment making readers easy to understand.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#pullrequestreview-5086574753" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#discussion_r3911503391" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

This is a good standard for the constant.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#discussion_r3911511172" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

This is good javadoc  format for the methods.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#discussion_r3911514744" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

This is a well-structured if-else statements.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#discussion_r3911535570" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Why not creating javadocs for these methods if the previous ones have?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#pullrequestreview-5086511128" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED

This is overall a nice job!
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 39. VIVE..AVAN `@double-Vgun` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/11#discussion_r3926672495" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Constructor brace is placed on a separate line
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/11#discussion_r3926695005" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Conditionals should be wrapped by curly brackets and the conditional should be placed on the next line 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/11#discussion_r3926716901" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Use K&R style brackets - curly brackets on line 47 instead of line 48
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/11#discussion_r3926767296" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

if, else and elseif statements should follow this following format
if (condition) ``{``
    statements;
``}`` else if (condition) ``{``
    statements;
``}`` else ``{``
    statements;
``}``

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/11#pullrequestreview-5104499240" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good job on handling errors raised, maybe one suggestion would be to state syntax for commands in the README file so that its more straightforward for the author to comment 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/81#discussion_r3926848668" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Could this use a boolean, enum, or exception with a descriptive name instead of an unexplained numeric status? This would make the control flow more obvious.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/81#discussion_r3926863642" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

unnecessary negation and nested expression. if (task != null) would express the same condition more directly and improve readability
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/81#discussion_r3926912993" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Good job avoiding magic numbers
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/81#discussion_r3926952488" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Good job coming up with TaskManager that centralizes task storage and task operations instead of keeping all task-management logic in Ace
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/81#pullrequestreview-5104702931" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 40. TAN .. YOU `@txythecegkid` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/42#discussion_r3920557822" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Would it be better to extract the Scanner-related//User-Input related code into a separate method for improved readability and maintainability?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/42#discussion_r3920563915" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Would it be better to clarify what the count variable represents—for example, whether it tracks the number of completed//incomplete//default tasks?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/42#discussion_r3920570492" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Great job using the method name echoUserCommand; it clearly conveys the method’s purpose.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/42#discussion_r3920587035" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

There should be a space between ``}`` and else.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/42#pullrequestreview-5097232937" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#discussion_r3920606393" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Nice job maximising code readability by using separate methods and classes for different purposes.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#discussion_r3920619635" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Would it be better to extract the logic for each command into separate methods? This would reduce the length of the if-else chain and improve readability.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#discussion_r3920629461" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Nice job avoiding magic numbers. The name `tasksCounter` clearly communicates its purpose.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#discussion_r3920632013" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Nice job on doing 'KISSing' code. it is clear and readable
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#pullrequestreview-5097284558" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 41. LE H..DANG `@dung0-o` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/35#discussion_r3920876688" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

I like that you refactored the codes to keep the method short and to avoid deep nesting
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/35#discussion_r3920879308" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Very short and clean `main` method, very easy to read, thanks.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/35#discussion_r3920886430" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Great usage of constants to avoid magic numbers
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/35#discussion_r3920893722" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Very clear naming of methods, it helps me understand what the methods do immediately.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/35#pullrequestreview-5097581730" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall, I find your codes very readable, very nice code quality.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#discussion_r3920816272" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

I like how you split up the otherwise long code line, making it easy to read
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#discussion_r3920827230" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Thank you for leaving the clear comment on the commonly hard-to-read ternary operation
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#discussion_r3920844310" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

I like that you named the variable `isDone`, making it clear that it is a boolean.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#discussion_r3920854294" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

I like that you format the `if-else` class of statement correctly, making it very easy to follow.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#pullrequestreview-5097517132" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall, I find that you followed the coding standard nicely. The codes are very easy to understand.
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 42. KIM ..YEON `@doyk0215` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/1#discussion_r3911117653" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good to see that you implemented exception handling throughout the code!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/1#discussion_r3911129112" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good job in following the coding standards
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/1#discussion_r3911142954" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Nice banner. We could replace this fixed array into a dynamic one for larger amounts of input.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/1#discussion_r3911146940" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Good to see OOP correctly implemented throughout the code!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/1#pullrequestreview-5086051530" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#discussion_r3911169524" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Good that you made a reusable DIVIDER to make code concise
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#discussion_r3911171186" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Good to see you followed the coding standards!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#discussion_r3911172146" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Nice implementation of OOP
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#discussion_r3911174716" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Good use of methods
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#pullrequestreview-5086117933" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 43. XU Y..IJUN `@Patrickkkkaa` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/74#discussion_r3944440395" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Method names should follow camelCase and start with a lowercase letter. Perhaps Greet() can be renamed to greet().
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/74#discussion_r3944441176" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Method names should follow camelCase and start with a lowercase letter. Perhaps Greet() can be renamed to greet().
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/74#discussion_r3944442732" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

The method name horlines could be more descriptive. Perhaps printHorizontalLine() would make the purpose of this method clearer.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/74#discussion_r3944444895" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

The code inside the class and methods should be indented consistently to improve readability and follow the coding standard.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/74#pullrequestreview-5125817824" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Method names should follow camelCase and start with a lowercase letter. Perhaps Greet() can be renamed to greet(). @ @
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/83#discussion_r3944463475" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Since by is only used within the Deadline class, could it be declared private instead of protected to reduce unnecessary visibility?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/83#discussion_r3944464381" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Since from and to appear to be used only within Event, could their visibility be reduced from protected to private to improve encapsulation?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/83#pullrequestreview-5125842319" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/109#discussion_r3944469821" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Could "bye" be extracted into a named constant, e.g. COMMAND_BYE, to avoid using a magic string and make its purpose clearer?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/109#discussion_r3944470658" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

The Scanner is not closed after it is no longer needed. Could it be closed before the program exits to ensure proper resource management?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/109#pullrequestreview-5125848198" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 44. SEOW..G SI `@seowcs` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/26#discussion_r3910979099" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

None of java files are in a package. Rule 27 requires every class to belong to a named package.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/26#discussion_r3910982555" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

markAsDone and markAsNotDone seems like redundant logic to me
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/26#discussion_r3910985455" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

nice job centralising the TYPE_ICON variable
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/26#discussion_r3910998414" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

good use of super.toString() method here
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/26#pullrequestreview-5085870058" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

great coding quality, overall pleasant to read and look at
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/37#discussion_r3910795558" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

 Missing package declaration (Rule 27), Anson.java not in a package

Rule 27 requires every class to belong to a named package.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/37#discussion_r3910802651" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Task.java has no package declaration, Rule 27 requires every class to belong to a named package.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/37#discussion_r3910827087" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Multiple continuation lines use a 4-space indent rather than the required 8-space (double-indent) continuation. (Rule 15)
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/37#discussion_r3910832142" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

seems quite redundant to have a boolean for mark as done and mark as notdone
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/37#pullrequestreview-5085660416" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/37#pullrequestreview-5085705013" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED

overall, quite good implementation, with a few minors lapses in code quality and logic
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 45. LAW .. YIN `@cheuk-yin` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/67#discussion_r3911505030" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Magic numbers here used, perhaps you could add a comment above handleCommand() to explain what these numbers in the input.substring function mean
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/67#discussion_r3911542836" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

WhitespaceAround violation according to Java coding standards. There should be spaces around the = symbol, ie. MAX_TASKS = 100
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/67#discussion_r3911603487" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Would be helpful to implement exception handling for index, since user could accidentally key in an invalid index
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/67#discussion_r3911630510" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

from and to variables may not be as descriptive, could use names like Start and End to allow user to understand it better
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/67#pullrequestreview-5086512965" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall very good, just minor issues.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3911807114" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Event variables 'from' and 'to' could be a little misleading, perhaps it is better to change it to 'start' and 'end' respectively
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3911813103" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Magic numbers used here to parse the input, perhaps it is better to give these variables a name, so that it is more understandable to others looking at the code

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3911823892" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Instead of writing all the code under main, it may be better to abstract out some functions, such as ListTask, MarkTask, UnmarkTask etc. This would make the while loop look less cluttered and easier to read.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3911886203" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Perhaps some exception handling can be done here, ie. ensure index is an actual valid index of a stored task before executing tasks[index].markAsDone(), to prevent out of bounds errors or invalid memory access.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#pullrequestreview-5086871489" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall very good, with things such as the ui testing. Just some minor issues found.
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 46. LEON.. WEI `@MatthewLeon888` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/12#discussion_r3911141307" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Its good that you changed the if-else logic to switch cases. It makes the code easier to read
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/12#discussion_r3911147944" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good practice to call scanner.close() when you are not using it.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/12#discussion_r3911162350" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

I like how you put all the print lines into one function to call
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/12#discussion_r3911169488" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Switch case is very clean and readable
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/12#pullrequestreview-5086081927" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#discussion_r3915220227" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Using private static final for a constant like LINE is very good idea
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#discussion_r3915252152" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

I like the use of using .startsWith() since it considers cases where the input is not exactly the command
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#discussion_r3915267541" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Constants being all capitalised is a good practice. Keep it up!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#discussion_r3915283791" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

I like how you use MAX_TASKS here because it allows you to adjust the size of the array of tasks easily.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#pullrequestreview-5091035454" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 47. PANG..HERN `@Pang2004` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/34#discussion_r3910809768" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Could banner be renamed to BANNER? Since it is a static final constant,  using uppercase would make its constant nature clearer and match LINE.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/34#discussion_r3910814320" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Would scanner or inputScanner be clearer than in? This would make expressions such as scanner.nextLine() easier to understand
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/34#discussion_r3910819588" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Could the loop condition be made more explicit, or could this logic be extracted into a runCommandLoop() method? The reader currently has to search for the break statement to understand when the loop ends.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/34#discussion_r3910828274" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Could these numbers be replaced with named command-prefix constants? The current values require the reader to count characters and could become incorrect if the command syntax changes.

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/34#pullrequestreview-5085675513" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#discussion_r3910734085" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

 I like that the divider is stored as a constant instead of being repeated throughout the program. Could the banner also be extracted into a constant for consistency

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#discussion_r3910737768" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

I like that the loop uses taskCount as its limit, so it does not access unused elements in the array.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#discussion_r3910743645" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Should the description be trimmed and checked for empty input? This could prevent tasks containing only whitespace.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#discussion_r3910746942" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

How should invalid input such as mark abc, mark 0, or mark 20 be handled? Currently, these inputs could terminate the program with an exception.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/73#pullrequestreview-5085594378" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 48. LEE ..FENG `@CF36` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/18#discussion_r3920627818" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

"E" could be extracted as a constant variable
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/18#discussion_r3924101525" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good job using named constants instead of magic literals
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/18#discussion_r3924130930" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Good inclusion of default branch to catch all possible cases
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/18#discussion_r3924144603" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Good use of guard clauses to reduce nesting
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/18#pullrequestreview-5097307739" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3920572468" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Good function name
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3920580295" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Comments have the correct format
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3920597374" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Array specifier attached to type which is correct
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3920612969" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

for loop wrapped in brackets, good job
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#pullrequestreview-5097248455" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

No problems found
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 49. ZOU ..YANG `@yy261` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#discussion_r3920894966" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

good job having guardrails for most task methods
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#discussion_r3920909604" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good job adding clear comments on all methods, but perhaps unnecessary for a comment for every single one line method?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#discussion_r3922094036" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

possible to merge the markAsDone and markAsNotDone together, like you did with createTask?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#discussion_r3922112624" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Nice job on the plural and singular part, minor detail that is hard to pick up on
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#pullrequestreview-5097603149" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/104#discussion_r3920819601" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Good comment, clear and succint
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/104#discussion_r3920856068" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

good use of guardrails here to prevent wrong input
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/104#discussion_r3920866776" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

good job maintaining camel case on all methods 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/104#discussion_r3920870259" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

nice job tagging methods that you are overriding
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/104#pullrequestreview-5097520558" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 50. CHIA..ITUS `@teetoozs` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3910627359" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

pretty long for the main code, maybe can split to other functions
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3910630041" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

maybe make the line as contant final ig
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3910632006" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

nice layout
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3910633415" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

i think no need za brackets
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#pullrequestreview-5085194436" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

ignore this idk how delete
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#pullrequestreview-5085483563" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

keep it up lol
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#discussion_r3910642841" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

can increment this instead of a constant variable
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#discussion_r3910643808" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

the main is bit long lol
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#discussion_r3910644929" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

good way in guarding against wrong inputs
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#discussion_r3910646272" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

interactive prompts to the user lol
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#pullrequestreview-5085499720" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED

coding quality tutorial
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 51. YUE ..SHUA `@j-122` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/3#discussion_r3921047152" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good naming and nice implementation of different messages
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/3#discussion_r3921057974" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

I like how informative the comments are. They help me understand the functions much easier.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/3#discussion_r3921084733" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Nice use of OOP to handle the different stages
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/3#discussion_r3921097021" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

I like how you are handling invalid inputs
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/3#pullrequestreview-5097771026" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Very good and robust code
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3920892042" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

The variables "input" and "list" are arrays.  Should they be in plural form? 
'''suggestion
        String[] inputs = formatInput(scanner);
        Task[] tasks = new Task[100];
'''
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3920912982" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

The number 100 provides no context. Can it be assigned to a constant variable to provide more context?
'''suggestion
        Task[] list = new Task[MAX_TASK_COUNT];
'''
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3920919577" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Good job! Very clean and concise.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#discussion_r3920928617" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

I like how you used these functions to avoid repetition for formatting your messages
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/63#pullrequestreview-5097599957" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall very nice and readable code
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 52. TAN ..HENG `@Kaishhhh` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3910842505" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Missing Javadoc on public class and public methods - public class Funky, public class Task, the Task constructor, markAsDone(), and markAsNotDone() all lack header comments. Only getters/setters are exempt, and this class does not have a getter for description
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3910849628" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Consistent brace usage on every if/while block, no missing-brace shortcuts, which the standard specifically warns against.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3910851816" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Good early-exit pattern with continue after handling list/mark/unmark, keeping the loop body from nesting deeply.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#discussion_r3910855348" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Agreed with Rd-75's comment.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/21#pullrequestreview-5085709217" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Nice work!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/79#discussion_r3910756275" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Inconsistent spacing around braces.

'''suggestion
        ``}``else ``{``
'''
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/79#discussion_r3910766756" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Missing Javadoc on the public class - public class Gizmo ``{`` has no header comment. The standard requires descriptive header comments for all public classes.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/79#discussion_r3910791054" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

main() is missing its args parameter (line 7: public static void main() ``{``) this is not just a style nit, it is a correctness issue. The JVM requires the exact signature public static void main(String[] args) to recognize a class as a runnable entry point; main() with no parameters won't work as the standard entry point.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/79#discussion_r3910807506" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Good use of early return in handleMarkCommand/handleUnmarkCommand for the invalid-index case, keeping nesting shallow.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/79#pullrequestreview-5085617828" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

Looks good!
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 53. THOW..ALEB `@CalebThow` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#discussion_r3920828427" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

It might be better to name the variable as "HORIZONTAL_LINE" as it is a constant variable and it tells the reader what the string looks like (horizontal and not vertical) without needing to read the value.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#discussion_r3920842048" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

I like that you declared the variable MAX_TASKS as people will know that "100" is not a magic number when they read your code.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#discussion_r3920850920" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

I like that you ignore case so that it does not matter if the user capitalises any of the letters.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#discussion_r3920861373" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

It might be better to use a more detailed variable name that gives a better idea of what it is counting.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#pullrequestreview-5097530149" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#discussion_r3920886436" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

I like that you capitalised "DIVIDER" as it lets people who read your code know that it is a constant variable.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#discussion_r3920899312" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

I like this feature of adding robot expressions.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#discussion_r3920904607" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

I like how you follow the naming conventions of setter methods as it makes it more readable.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#discussion_r3921067692" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

I like how this variable is named as it specifies that this variable counts specifically the number of tasks.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/62#pullrequestreview-5097592936" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 54. HEU .. HUI `@produdepunk` (11 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#discussion_r3911475960" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

too many if else statements here
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#discussion_r3911501895" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

use of magic numberss
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#discussion_r3911518396" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

good use of try catch
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#discussion_r3911520297" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

use of magic numbers
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#pullrequestreview-5086478264" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Completion of second review
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#pullrequestreview-5086552110" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

completion of second review
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/45#discussion_r3911393538" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Good work on keeping your variable names in camelCase
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/45#discussion_r3911397647" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Good use of the printf function here
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/45#discussion_r3911412273" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Keep up, you used the overriding of the toString correctly
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/45#discussion_r3911421146" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Well done on complying with the code standard
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/45#pullrequestreview-5086384949" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED

Review of the coding standard
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 55. ZEPH..NKAI `@zephtzk` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#discussion_r3911170365" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

would it be better to use "else if" instead of "if"?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#discussion_r3911436210" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

i like how your code is clearly structured
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#discussion_r3911449457" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

i like that you have a constant string for the same indent throughout your code
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#discussion_r3911461310" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

i like that you kept to the recommended method length
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#pullrequestreview-5086119286" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/89#discussion_r3911119407" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

i like the use of line spacing in between imported library and main code
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/89#discussion_r3911129865" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

i like that u leave no space between "main" and "(String....)"
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/89#discussion_r3911132155" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

i like that u included a space between "(...)" and "``{``"
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/89#discussion_r3911140234" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

is this comment necessary?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/89#pullrequestreview-5086053672" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 56. KOH ..G DE `@Yong-De` (18 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#discussion_r3910822039" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Very good use of toString()!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#discussion_r3910830800" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Neat Main but I think can be a seperate object? Feels like theres too many methods with main.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#discussion_r3910835380" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Maybe some sort of Task manager would be better?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#discussion_r3910836778" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Input/Edit manager could be good here
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#pullrequestreview-5085688154" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#pullrequestreview-5085697218" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#pullrequestreview-5085701989" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#pullrequestreview-5085703388" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/24#pullrequestreview-5085708154" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

**Review Status:** COMMENTED

Very neat overall, but main could use some refactoring
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3910847757" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Maybe the line break can be a constant?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3910851000" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

Main feels very bloated. Could be a good idea to separate the methods into objects
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3915676420" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

Large else ifs are clunky to read. A switch case might be better here
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3915688797" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

Break feels quite out of place. Setting the while condition to false might be more readable
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#pullrequestreview-5085714672" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#pullrequestreview-5085718419" expanded>
<div slot="header">

**15 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#pullrequestreview-5091565687" expanded>
<div slot="header">

**16 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#pullrequestreview-5091579805" expanded>
<div slot="header">

**17 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#pullrequestreview-5091585443" expanded>
<div slot="header">

**18 :fas-comment:**
</div>

**Review Status:** COMMENTED

I think your code while it is understandable for now, could use more Object Orienting.
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 57. LIM .. WEI `@Lim-Yu-Wei` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/1#discussion_r3910776950" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

current is vague — current what? It holds the test case being assembled, so something like current_case would say that directly. Same for section at L49, which could be current_section.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/1#discussion_r3910778144" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Why build dict[str, object] here when TestCase is already defined at L15? Accumulating TestCase objects directly would keep the type information the dataclass provides, instead of converting later.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/1#discussion_r3910780321" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

parse_test_plan is doing too much at mixed abstraction levels. It owns a hand-rolled state machine (in_code_block, code_lines, section, current), a nested helper that mutates outer state via nonlocal (L53–54), and validation with error raising. That's the textbook's SLAP / "one level of abstraction per function" point. The nonlocal is the sharp end of it — it's a signal the nested function and its parent are entangled rather than separated.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/1#discussion_r3910781564" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

the magic strings "inputs" and "expected output". They're both set members here and dict keys at L59, so a typo in one place silently breaks the pairing. Named constants (or an enum) fix that.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/1#pullrequestreview-5085640974" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3910734593" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Consider adding a short Javadoc here with an @return explaining what the icon stands for — it'd match the style of the other methods in this class.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3910748938" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Same as my comment above — getDescription() has no header comment either. These two are the only public methods in the class without one, so it looks like an oversight rather than a choice. Adding Javadoc with @return to both would make the class consistent.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3910750547" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

The "X" and " " here are bare literals carrying meaning. " " especially — a single space is easy to mistake for an empty string, and nothing in the code says it means "not done". Named constants like ICON_DONE and ICON_NOT_DONE would make the intent clear.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#discussion_r3910754810" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Nice — both of these have proper Javadoc, and the descriptions actually say what the method does instead of just restating the name.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/31#pullrequestreview-5085594903" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 58. LEE ..XUAN `@Maxkedd` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/59#discussion_r3911376517" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good comments, I should add them too
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/59#discussion_r3911396021" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

No issues with naming, good job
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/59#discussion_r3911405467" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Good  use of 'final' makes things clear
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/59#discussion_r3911412027" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Adding many helper functions makes the code clearer. Looks good
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/59#pullrequestreview-5086365167" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall looks pretty good, not much to comment about. 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#discussion_r3911459751" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

should just use constant for the whole bye message

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#discussion_r3911476739" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

too many if else, i think switch case is clearer
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#discussion_r3911482471" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Overall looks fine, in the future can add the prints into classes
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#discussion_r3911495359" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

comments are hard coded, so can store into constants instead
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/94#pullrequestreview-5086459193" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall is fine, although readability can be improved
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 59. KOH ..IVER `@Oliver-koh` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/69#discussion_r3920662520" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

i love this guide query! 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/69#discussion_r3920680016" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

nice use of a string constant

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/69#discussion_r3920732835" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

good use of protected access modifier 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/69#discussion_r3920749797" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

interesting use of abstract.

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/69#pullrequestreview-5097345218" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#discussion_r3920585024" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Nice use of constant variables
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#discussion_r3920610814" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

nice use of super from the inheritance hierarchy.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#discussion_r3920613941" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

calling constructor of parent class reduces retyping code. nice!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#discussion_r3920629160" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

For this project, a constant string is better:

  private static final String DIVIDER = "____________________________________________________________";

  The divider is fixed, short, and used repeatedly, so the constant avoids duplication and makes it easy to
  change later.

  A for loop and method would be useful if the length were configurable:

  private String createDivider(int length) ``{``
      return "-".repeat(length);
  ``}``

  But that would be unnecessary complexity for the current requirement.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#pullrequestreview-5097261993" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 60. VISH..AMAI `@KRAZYZECTRON` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/42#discussion_r3920894401" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good consistent use of camelCase naming convention
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/42#discussion_r3920897011" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Missed space between ``}`` and else
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/42#discussion_r3920902615" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Good overall code structure and coding standards
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/42#discussion_r3920907005" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Can combine to 1 line i think
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/42#pullrequestreview-5097602535" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/44#discussion_r3920816546" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Good comments to make someone new understand the code's functionn
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/44#discussion_r3920823797" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Good code structure everything is neatly organised 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/44#discussion_r3920831982" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Good constant use of camelcase names
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/44#discussion_r3920839045" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Good code organisation
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/44#pullrequestreview-5097517422" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 61. KYLE..O YU `@Kytersaurus` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/33#discussion_r3911368289" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

There seems to be an inconsistent use of spaces in this function. Maybe it is because of a deleted line of code?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/33#discussion_r3911384931" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good use of Java docs convention. I like how you separated the two variables.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/33#discussion_r3911389637" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

This is good practice. I like how u make the number of chores a separate variable.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/33#discussion_r3911400251" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Good comments given for the main file. It is very easy to understand what the program does from these comments.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/33#pullrequestreview-5086355719" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

I have made some reviews on your work. It is mostly well done with only a minor error.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/84#discussion_r3911464865" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

I like how there are no deep nesting in this block of code. It makes it very easy to see the different command cases.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/84#discussion_r3911472478" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

This expression is easy to understand and not complex. I like how you combined the method for parsing all the commands together.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/84#discussion_r3911482049" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

The code is structured very logically. I like how you separated the default messages to different methods for greater readability.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/84#discussion_r3911495498" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

The string in the print statement is considered a magic number. Maybe make it a public final String variable instead?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/84#pullrequestreview-5086465253" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

I have reviewed your work. It is mostly great, just some issues with the magic number classification in this course.
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 62. BRYA..G YU `@Bryan-chua` (16 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#discussion_r3910258320" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

can just do command.equals()
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#discussion_r3910262593" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

if user only types "mark", parts[1] will be out of bounds
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#discussion_r3910280256" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

list.get(index) will give out of bounds if user provide number greater than the list size
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#discussion_r3910286397" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

should have standard name, markAsDone
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#pullrequestreview-5085071383" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#pullrequestreview-5085076614" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#pullrequestreview-5085098150" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#pullrequestreview-5085104377" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#discussion_r3910294832" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

dont need the ==true
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#discussion_r3910309420" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

can split by whitespaces
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#discussion_r3910317063" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

can split by whitespaces
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#discussion_r3910321697" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

good bound checking
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#pullrequestreview-5085113759" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#pullrequestreview-5085130475" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#pullrequestreview-5085139776" expanded>
<div slot="header">

**15 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/90#pullrequestreview-5085144333" expanded>
<div slot="header">

**16 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 63. TAN .. JUN `@J-unn-y` (18 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/57#discussion_r3920889454" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

avoid deep nesting
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/57#discussion_r3920895723" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

should incorporate levels of abstraction using SLAP
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/57#discussion_r3920900606" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

nice job using simple naming functions
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/57#discussion_r3920902350" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

nice job avoiding magic numbers
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/57#pullrequestreview-5097597086" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/57#pullrequestreview-5097603900" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/57#pullrequestreview-5097609097" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/57#pullrequestreview-5097610903" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/57#pullrequestreview-5097611400" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

**Review Status:** COMMENTED

nice job
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#discussion_r3920822448" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Nice job following Javadoc comment format
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#discussion_r3920826310" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

Nice job with naming standards
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#discussion_r3920828905" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

nice job for using capital for constants
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#discussion_r3920848287" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

magic command in this case may be confusing? users have to refer back to this. Magic numbers are often more useful when they are used multiple times?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#pullrequestreview-5097523373" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#pullrequestreview-5097527969" expanded>
<div slot="header">

**15 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#pullrequestreview-5097530685" expanded>
<div slot="header">

**16 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#pullrequestreview-5097551964" expanded>
<div slot="header">

**17 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/80#pullrequestreview-5097556214" expanded>
<div slot="header">

**18 :fas-comment:**
</div>

**Review Status:** COMMENTED

looks good! 👍
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 64. ONG ..SAAC `@ong04` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/56#discussion_r3910707303" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

I like that you extracted the graphical string to outside the code
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/56#discussion_r3910710208" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

i like that you customised the colours
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/56#discussion_r3910730268" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

I like that you have added character to your chatbot, but is it a bit excessive? I suggest making a randomized boolean so your chatbot only makes a comment sometimes

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/56#discussion_r3910744246" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Is there excessive indentation here? Could any of the code be extracted out? is there too much low level code?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/56#pullrequestreview-5085566515" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3910810746" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Would it bemore readable if there were some comments to guide the reader?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3910818373" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

I like that code containing different purposes are separated from each other
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3910843603" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Is this slightly generic? divider or horizontalLine would be clearer
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#discussion_r3910854035" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

could these could be extracted as named constants instead?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/85#pullrequestreview-5085676569" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 65. SAM ..NTHA `@Rixte` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#discussion_r3911131605" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

If subclasses don't need direct access, you could eventually make them:
private String description;
private boolean isDone;
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#discussion_r3911135038" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good job using isDone as the boolean variable name. The is prefix makes it immediately clear that the variable represents a boolean state, and it follows the coding standard.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#discussion_r3911138946" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Good use of Override for toString(). This makes it clear that the method is intentionally overriding the superclass implementation.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#discussion_r3911142693" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Consider whether getStatusIcon() could use constants for "X" and " " if these values are used in multiple places. This could make the meaning of the status symbols clearer and avoid magic literals.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/43#pullrequestreview-5086069166" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/59#discussion_r3911169051" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Would it be worth moving the banner into a constant or another class if the banner is reused elsewhere? For now, keeping it here is reasonable since it is only used by main().
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/59#discussion_r3911185772" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

There are no long boolean expressions or nested conditions that force the reader to mentally evaluate several things at once. So this is good.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/59#discussion_r3911215879" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Good use of a named constant for the maximum expected list size instead of using the magic number 100 directly. This makes the purpose of the value clearer.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/59#discussion_r3911221911" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Good separation of responsibilities in getTask(). The task lookup and validation logic is kept in one place instead of being duplicated in markAsDone() and markAsNotDone().
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/59#pullrequestreview-5086117255" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 66. GAN ..AYNA `@DaynaG3` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/14#discussion_r3920855160" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Would be good to use a constant variable for this in case of future changes
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/14#discussion_r3920872604" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good job practicing SLAP, very good abstraction of the different functions
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/14#discussion_r3920889068" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Good use of regex for more efficient pattern matching
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/14#discussion_r3920897550" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Good organisation of classes to packages
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/14#pullrequestreview-5097559350" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#discussion_r3921092062" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Very descriptive and clear comments that help the reader understand what each method does
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#discussion_r3921137211" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

I suggest that you use a constant variable for the array declaration. i.e. MAX_TASKS to avoid magic numbers
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#discussion_r3921151538" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

good implementation of OOP, Task class to define a task object 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#discussion_r3921166307" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Good application of Java Polymorphism and Class inheritance
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/55#pullrequestreview-5097819988" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 67. ALDA..EREZ `@johnalday10` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#discussion_r3910782738" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good use of break, makes the control flow clearand guards against deep nesting.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#discussion_r3910785773" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good check against an empty input, friendly UI
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#discussion_r3910799762" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Can be put into a helper method to prevent code duplication

```
public void displayDivider() ``{``
        System.out.println(("\t=============================================");
``}``
```
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#discussion_r3910815729" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Can consider moving UI elements like scanner and all the display code to a different class dedicated to displaying UI elements.

```
public class Ui ``{``
    //display methods
``}``
```
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/29#pullrequestreview-5085647243" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Nice and neat code. Suggested some structural changes here and there.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/41#discussion_r3910683045" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

getter/setter methods are missing for this boolean variable
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/41#discussion_r3910686632" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Use private instead of protected, as protected breaks encapsulation by giving access of the variable to other classes in the same directory.

```
private String description;
private boolean isDone;
```
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/41#discussion_r3910688916" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Redundant comment, instead we should describe why a ternary was used as a design choice
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/41#discussion_r3910690555" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Good use of override, this will make displaying the data much easier
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/41#pullrequestreview-5085542085" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall good implementations. Some changes suggested.
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 68. THAM.. JIE `@DemiSushi` (18 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#discussion_r3920884413" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Using if-else statement works fine without issues. But maybe try add a switch-case would make it look more cleaner/presentable
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#discussion_r3922408477" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Little nice touch would be to allow the system to accept uppercase inputs i.e LIST
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#discussion_r3922496337" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

The try block is too large (it wraps business logic and UI printing that cannot throw NumberFormatException).
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#discussion_r3922530540" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Method declarations must have a single space between the parameter parenthesis
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#pullrequestreview-5097590245" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#pullrequestreview-5099375637" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#pullrequestreview-5099475786" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#pullrequestreview-5099515594" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/87#pullrequestreview-5099577393" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall looks good. Left a few minor comments regarding coding standards and exception handling.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#discussion_r3920897314" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Would use switch-case as it may look the code a little bit more cleaner
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#discussion_r3920905035" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

Code here looks good to me and clean so no issues from my side
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#discussion_r3920981440" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

A little addition I would add is to add .tolowercase() to make it more user friendly (i.e LIST/List)
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#discussion_r3920995184" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

I like the add of comments for this Task.java file, makes it quick and easy to understand each and every code and know what it does
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#pullrequestreview-5097605599" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#pullrequestreview-5097613721" expanded>
<div slot="header">

**15 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#pullrequestreview-5097700034" expanded>
<div slot="header">

**16 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#pullrequestreview-5097714206" expanded>
<div slot="header">

**17 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#pullrequestreview-5099598192" expanded>
<div slot="header">

**18 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall looks great, no major issues. Keep up the good work
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 69. LIM ..AVIN `@gavinlimsh` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/48#discussion_r3920810674" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good use of Javadoc comments in the correct form throughout the code.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/48#discussion_r3920826063" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Maybe can use "isDone" instead of "isMarkAsDone".
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/48#discussion_r3920828911" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Good use of fallback checker in each of your methods!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/48#discussion_r3920845997" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Good naming conventions for all methods throughout the code.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/48#pullrequestreview-5097511584" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Looks good! Nice batman logo! 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/86#discussion_r3920874707" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Nice job avoiding deep nested loops.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/86#discussion_r3920880902" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Easy to understand the code block without complicated logic.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/86#discussion_r3920882652" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Easy logic to follow without overcomplicating things.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/86#discussion_r3920895734" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Add more methods to simplify the code blocks and to incorporate more complicated functions.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/86#pullrequestreview-5097579548" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

Looks good, but there should be more code to implement more features.
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 70. MUHA..AHIM `@officialasyrafrahim` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/23#discussion_r3921553486" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Commendation: your method naming follows the coding standards, keep it up!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/23#discussion_r3921563073" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Similar sentiments, consider using seperate if statements for mark and unmark.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/23#discussion_r3921575171" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Consider using a switch case statement if possible. It will help with maintainability and modularity.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/23#discussion_r3921587162" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Noticed that this style of divider is implemented in other iPs as well. Consider creating a dynamic divider that can be resized according to the user's display size and/or needs.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/23#pullrequestreview-5098357730" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/108#discussion_r3920568267" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Coding Standard: will it be possible to use constants to define the substrings that we want to use?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/108#discussion_r3920590926" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Coding standard: consider using standard names for setters. e.g. setMarkAsDone(), setMarkAsNotDone()
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/108#discussion_r3920611723" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Coding Standard: would it be possible to use switch cases here?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/108#discussion_r3920616030" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Good use of camel case! Thumbs up from me!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/108#pullrequestreview-5097244029" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 71. BALA..ANTH `@CodinShrek` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/18#discussion_r3920622635" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

I like the use of SCREAMING_SNAKE_CASE and private static final
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/18#discussion_r3920717540" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

I like the use of the descriptive verb-based name. I notice it in other places in the file, too
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/18#discussion_r3920725489" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

I like the use of descriptive camelCase naming here
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/18#discussion_r3920746030" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

I like the use of the plural name for the array variable, adhering to the coding standards
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/18#pullrequestreview-5097301658" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#discussion_r3920817334" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Could 100 be replaced with a named constant such as MAX_TASKS?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#discussion_r3920826084" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Could this array use a more descriptive name? The name 'parts' doesn't tell the reader what the values exactly represent
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#discussion_r3920843338" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

I like how the horizontal separator is represented by the descriptive constant HORIZONTAL_LINE as it avoids unexplained presentation literals and makes its purpose immediately clear
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#discussion_r3920861502" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Do subclasses need direct access to description and isDone? If not, could these fields be private so that task state remains encapsulated within Task?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#pullrequestreview-5097518230" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 72. KATA..EDDY `@Rohita-29` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/30#discussion_r3915439905" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

tasks is a fixed-size array , but addTodo/addDeadline/addEvent never check taskCount before writing to it, adding an 101st task throws ArrayIndexOutOfBoundsException and crashes the app. Consider a capacity check, or ArrayList instead.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/30#discussion_r3915442913" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

tasks is a fixed-size array , but addTodo/addDeadline/addEvent never check taskCount before writing to it, adding an 101st task throws ArrayIndexOutOfBoundsException and crashes the app. Consider a capacity check, or ArrayList instead.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/30#discussion_r3915444615" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

tasks is a fixed-size array , but addTodo/addDeadline/addEvent never check taskCount before writing to it, adding an 101st task throws ArrayIndexOutOfBoundsException and crashes the app. Consider a capacity check, or ArrayList instead.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/30#pullrequestreview-5091290171" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3915389053" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

It'd round things out nicely to add the same short summary to Todo, Deadline, and Event so the whole hierarchy is consistently documented
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3915396618" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

It'd round things out nicely to add the same short summary to Todo, Deadline, and Event so the whole hierarchy is consistently documented
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3915399248" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

It'd round things out nicely to add the same short summary to Todo, Deadline, and Event so the whole hierarchy is consistently documented
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3915505079" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

The coding standard's own try-catch example uses catch (Exception exception), not an abbreviated e. Since we're already naming the specific exception type here, spelling out the variable too would read more consistently
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#discussion_r3915510259" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

rest just means "whatever's left of the line', it doesn't tell the reader it's actually the task's description-plus-date-info before splitting. A more descriptive name would make the flow easier to follow at a glance
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/72#pullrequestreview-5091230645" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 73. WANG..CHEN `@77chenchen` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/67#discussion_r3910286701" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

The parameter taskCount is being reused as a local variable here. To keep each variable to one purpose, could you calculate the updated count using a separate variable instead?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/67#discussion_r3910288226" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

The name markTask is misleading because this method can both mark and unmark a task. Could you use a name that reflects both behaviours, such as setTaskDoneStatus?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/67#discussion_r3910288894" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

The name parts is rather vague and does not indicate what the array contains. Could you use a more descriptive name, such as deadlineParts?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/67#discussion_r3910290572" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

The names fromSplit and toSplit describe how the values were produced rather than what they contain. Could you use names such as eventAndTimeParts or eventTimeParts to make the parsing logic easier to understand?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/67#pullrequestreview-5085104683" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#discussion_r3910256986" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Please remove the trailing whitespace on this blank line.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#discussion_r3910260630" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Class-scope variables should have sufficiently descriptive names. Would dueDate be clearer than by?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#discussion_r3910262851" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Class-scope variables should have sufficiently descriptive names. Would startDate and endDate be clearer than from and to?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#discussion_r3910265179" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

This line exceeds the 120-character limit. Could you wrap it at an appropriate point to improve readability?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/75#pullrequestreview-5085070064" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

reviewed by Wang Qichen
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 74. PATT..KEYA `@nickpatt` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/38#discussion_r3920524288" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

I believe this class file has to be in some package according to the se edu coding standard. Let me know if this is incorrect though!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/38#discussion_r3920537573" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

This file looks pretty good! I think the naming conventions are well formatted and align across the file from what I see
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/38#discussion_r3920557217" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

I do like the comments and breadth of the comments to explain each method
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/38#discussion_r3920567908" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Both the variable names and comments here follow the coding standards perfectly.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/38#pullrequestreview-5097196647" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** CHANGES_REQUESTED

Everything looks good except for one quick fix! The Foodielover file must be in a package, but everything else follows the coding standards properly.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#discussion_r3920587585" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

It might be useful to put any numbers that arent 0 or 1 into variables to avoid magic numbers!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#discussion_r3920595513" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

The main method is completely fine to have something this big but it might be easier to understand if we split up this into two methods just to make it easier to follow!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#discussion_r3920598081" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

This file looks mostly good! Naming conventions and comments are well made and explained
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#discussion_r3920603209" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

I like this method, helps save redundant lines.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/106#pullrequestreview-5097264749" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** CHANGES_REQUESTED

Hey, this looks mostly great! The only possible change I could think of was to remove the magic numbers and split up the main method, but these aren't required or anything
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 75. NAZA..VICH `@nabijonzzz` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/45#discussion_r3911602453" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

main handles the banner, greeting, storage, the loop, and every command body inline — you have to read all ~55 lines to follow the flow. Extracting printGreeting(), printGoodbye(), listTasks(...), markTask(...), addTask(...) would let main read as a short summary of what the program does (single level of abstraction).
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/45#discussion_r3911605392" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

tasksAdded is used both as the task count and as the next free index, and the -ed ending makes it sound like a flag. taskCount or numTasks signals "this is a number" more directly.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/45#discussion_r3911607419" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Two things: (a) the real exit (bye) is buried in an else if, so the loop end isn't visible without scanning the whole body; (b) scanner.nextLine() with no hasNextLine() check throws NoSuchElementException if input ends without bye (piped input, or the automated text-UI tests later). while (scanner.hasNextLine()) fixes both.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/45#discussion_r3911609828" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

The class comment describes a task list, but Task models a single task. Something like "Represents a single task with a description and a done status." matches what the class actually is.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/45#pullrequestreview-5086628073" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good work, would be good if you fixed main and minor flaws 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/68#discussion_r3911131783" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

The class header comment is inside the class body, above the name field, so it documents the field rather than the class
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/68#discussion_r3911139306" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

These @param tags have no description
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/68#discussion_r3911147310" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

it is a small mistake, but there is an extra space after ( in String.format( "..."...
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/68#discussion_r3911164419" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Two Javadocs in a row
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/68#pullrequestreview-5086069488" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

good work overall, just make sure you fix minor flaws and do according to coding standards
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 76. TRAN..HIEN `@ducthien-k24` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/52#discussion_r3910291471" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Since TaskList is mutable (its internal task array changes over time), would tasks (camelCase) be more accurate than TASKS?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/52#discussion_r3910294909" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

What happens if taskCount reaches MAX_TASKS? Might be worth guarding against an ArrayIndexOutOfBoundsException here.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/52#discussion_r3910304665" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Any reason for assigning taskId inside the condition here? Splitting it into a separate line before the if might be a bit easier to read at a glance.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/52#discussion_r3910319165" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

I like that you added a trailing comment explaining the 1-indexed to 0-indexed conversion here
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/52#pullrequestreview-5085110305" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Nice refactor overall - splitting Task, TaskList, and Ui makes responsibilities much clearer, and I like how the UI messages are centralized in Ui.java instead of scattered across the logic
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#discussion_r3910248304" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

I like how this is organized - very easy to follow, and I like that each command case delegates to its own method (printTaskList, markTask, unmarkTask) instead of cramming everything into one big block.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#discussion_r3910252617" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Is there a particular reason for declaring "from" and "to" on the same line?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#discussion_r3910254113" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Perhaps a space before "``{``" here?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#discussion_r3910258250" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Maybe a blank line before @OverRide here? I noticed this in a couple of other spots too.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/78#pullrequestreview-5081499929" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall this looks solid for this stage — the task hierarchy (Task → Todo/Deadline/Event) is clean and the command loop in Bob.java is easy to follow.
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 77. GAND..ANAV `@ProNoob116` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/26#discussion_r3910701824" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Great job following the SE-EDU Java coding standard here by starting the method description with a third-person verb ('Returns')!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/26#discussion_r3910709050" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Perfect adherence to the coding standard here! You correctly used SCREAMING_SNAKE_CASE for this static final constant.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/26#discussion_r3910711729" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Excellent naming convention for this boolean variable. Using the is prefix (isDone) perfectly matches the intermediate Java standard.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/26#discussion_r3910715873" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Nice attention to detail making sure the @param description ends with a full stop, as required by the SE-EDU Javadoc standard.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/26#pullrequestreview-5085561515" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/88#discussion_r3910747986" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Great job following the readability guidelines by extracting the magic number 100 into a properly named MAX_TASKS constant
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/88#discussion_r3910752262" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

The variable name taskIndex is very clear and intention-revealing compared to something generic like index or i. Good naming here
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/88#discussion_r3910755705" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Nice use of SLAP (Single Level of Abstraction Principle) by extracting the massive if-else routeing logic out of the main method and into this executeCommand helper method. It makes the main loop much easier to read
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/88#discussion_r3910757598" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Excellent boolean naming here. Using the is prefix (isDone) makes the code read more like a natural language question when used in conditional statements.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/88#pullrequestreview-5085608937" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 78. DANG..THAM `@Pratham-tech` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/25#discussion_r3911459214" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

could be made into another method and keep the final else for error displaying?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/25#discussion_r3911461469" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

good use of override for better implementation
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/25#discussion_r3911478367" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

nice use of attribute, still uses some magic constants
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/25#discussion_r3911481865" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

good work overall!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/25#pullrequestreview-5086458521" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/96#discussion_r3911389341" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

attributes are named well overall, camelcase followed.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/96#discussion_r3911396554" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

method names are intuitive, follow camelcase too.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/96#discussion_r3911401017" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

packaging is followed as per coding standard, good job!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/96#discussion_r3911410826" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

private constructor allows no obj creation outside this class, great!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/96#pullrequestreview-5086379917" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 79. ZHOU..EIYI `@JamesZ1110` (13 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/5#discussion_r3911442284" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good: structure clear and readable
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/5#discussion_r3911460284" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

methods are foucsed and the indentation is clean. 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/5#discussion_r3911466878" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

getList() may be misleading, what about printList()?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/5#discussion_r3911491182" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

The fields are private with good encapsulation.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/5#pullrequestreview-5086440124" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#discussion_r3914255211" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

maybe can consider defining it as a named constant, e.g. MAX_TASKS instead of magic number 100. 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#discussion_r3914336625" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Maybe can consider extracting the duplicated task-number parsing logic into a helper method.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#discussion_r3914344047" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Good use of descriptive names such as itemCount and numberString
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#discussion_r3914347124" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

The code is well-structured and consistently indented
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#pullrequestreview-5089820479" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#pullrequestreview-5089915058" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#pullrequestreview-5089924119" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#pullrequestreview-5089927835" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 80. HENG.. HEN `@lololol8484` (16 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#discussion_r3915080812" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good Javadoc comments
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#discussion_r3915246255" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Would it be better to just use -1 directly here? Since -1 is a conventional sentinel value for indicating a special/unsuccessful return condition, I don't think we need a separate EXIT_REQUESTED constant.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#discussion_r3920354435" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Good change to avoid magic numbers
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#pullrequestreview-5090870506" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#pullrequestreview-5091065974" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#pullrequestreview-5097017175" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#pullrequestreview-5097031673" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED

High quality code but perhaps some constants are not needed
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3911150083" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Maybe the banner should be a static final attribute in Friday instead of a variable in main
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3914087661" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

Maybe add Javadoc comments
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3914153370" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

Maybe use a more informative name like parts or wordList
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#discussion_r3914181268" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

Maybe just check if ("bye".equals(word)) and break if true. This avoids the nested if else
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#pullrequestreview-5086093550" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#pullrequestreview-5089626361" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#pullrequestreview-5089700783" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#pullrequestreview-5089734195" expanded>
<div slot="header">

**15 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/36#pullrequestreview-5090256801" expanded>
<div slot="header">

**16 :fas-comment:**
</div>

**Review Status:** COMMENTED

Functional code but naming could be improved and logic could be cleaned up to avoid nested if else
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 81. NG Z.. HOU `@nathanng-boop` (10 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/16#discussion_r3920859182" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

There seems to be incomplete Javadoc comments here. 
Good job on everything else though, it looks good to me.
All your other codes seems according to the Java coding standard.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/16#discussion_r3920889316" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Maybe can add in comments to briefly describe the inputs (@param ...)
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/16#discussion_r3923361688" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Clean and neat code with comments, hence easy to understand. Nice!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/16#discussion_r3923370741" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

I like that there are different methods for handling different commands, makes the code easy to read. 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/16#pullrequestreview-5097563663" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Looks good to me. Good job!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/16#pullrequestreview-5100514062" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall amazing job!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/46#discussion_r3921107795" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Can add Javadoc comments to briefly describe the methods, parameters, etc.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/46#discussion_r3921129399" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Echoing on what Gabriel mentioned, I agree that the code is clean, neat and according to the coding standard as well. 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/46#discussion_r3921138863" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

I like that you use the switch case function, makes the code neater and easier to understand.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/46#pullrequestreview-5097836785" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good job overall. 
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 82. LAM ..ERRY `@LCY-0976` (14 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/48#discussion_r3920937249" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

good to use method to embed the code
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/48#discussion_r3920952422" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

good to make a class template
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/48#discussion_r3920956149" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

I think use abstraction is better. make this class to be virtual
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/48#pullrequestreview-5097649795" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/48#pullrequestreview-5097669253" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/48#pullrequestreview-5097673353" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#discussion_r3920852061" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

I think you are doing a good job. You create a template class 'Task' and class 'Deadline inherit from it. This make your code clean and manageable 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#discussion_r3920857680" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

I think maybe it is better to use switch?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#discussion_r3920870585" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

good. using method to embed the code. improve readability
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#discussion_r3920881373" expanded>
<div slot="header">

**10 :fas-comment:**
</div>

I think it is better to use abstraction. make this class virtual.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#pullrequestreview-5097556077" expanded>
<div slot="header">

**11 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#pullrequestreview-5097561992" expanded>
<div slot="header">

**12 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#pullrequestreview-5097575339" expanded>
<div slot="header">

**13 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/102#pullrequestreview-5097586725" expanded>
<div slot="header">

**14 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 83. RASM..ENTO `@WilliamKentoRasmussen` (9 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3910321122" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Nice name!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3910327377" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Maybe add fail saves for non integers in mark and unmark functions 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3910332796" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

And you could split up the different commands into different functions.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#pullrequestreview-5085143711" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#discussion_r3910272091" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

I like how you have made constants for each string prefix thereby avoiding magic strings.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#discussion_r3910296468" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

You could make the commad, taskCount and tasks global class variable, so you do not need to pass them down through multiple functions.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#discussion_r3910300919" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

You could add a failsafe if the substring is not a integer
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#discussion_r3910308489" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

Split the condition into multiple boolean to make it more readable please
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#pullrequestreview-5085088514" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

**Review Status:** COMMENTED

No major mistakes. Well done
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 84. SHEN..CONG `@yuncongshen` (8 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3911168011" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

comments not that long,can use // 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3911169480" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

line length abit long 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3911171570" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

code is clean and easy to read
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#discussion_r3911173432" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

can use // 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/82#pullrequestreview-5086115940" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/88#discussion_r3911123265" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Good job in following correct naming of constants using all caps
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/88#discussion_r3911157048" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

method naming is good throughout and follows correct camel case
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/88#pullrequestreview-5086058611" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 85. KOH .. HOW `@ka-how` (8 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/60#discussion_r3920576699" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Perhaps it might be better to place this class in a package? 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/60#discussion_r3920589411" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Might want to add a Javadoc for this method
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/60#discussion_r3920638214" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

The main method handles user interaction, command parsing, task creation, task modification, and output. Splitting these responsibilities into smaller methods might improve readability
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/60#pullrequestreview-5097253141" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/107#discussion_r3920599209" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Good adherence to layout conventions: clear method naming, 4-space indentation, and braces around the loop body
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/107#discussion_r3920604906" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Good boolean naming: the is prefix makes the variable’s meaning immediately clear
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/107#discussion_r3920646658" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Good constant naming: MAX_TASKS follows the required uppercase underscore-separated convention
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/107#pullrequestreview-5097277218" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 86. LAU .. WEN `@zzzwun` (8 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#discussion_r3911658398" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

nice assigning the DIVIDER rather than printing the whole line everytime
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#discussion_r3911666628" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

nice assigning of each command as final variables
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#discussion_r3911688735" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

nice separating into the different functions
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/8#pullrequestreview-5086693918" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/25#discussion_r3911564027" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Nice declaring this as a const instead of printing the whole divider everytime
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/25#discussion_r3911570129" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

good assignment of MAX_TASKS as a variable rather than magic number
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/25#discussion_r3911573994" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

could have used switch-case here, but either works
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/25#pullrequestreview-5086582982" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 87. TI K..KYAW `@Nickyi29` (8 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/34#discussion_r3910271478" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

The main is doing too much, should split the methods
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/34#discussion_r3910276531" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

the 100 here is a magic number, there is no explanation
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/34#discussion_r3910286321" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Repeated print lines
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/34#pullrequestreview-5085087652" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall well done, there are some minor improvements that could be made.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/41#discussion_r3912595156" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

use of magic number, what does 7 signify
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/41#discussion_r3912596769" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

use of magic number, what does 5 signify
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/41#discussion_r3912598497" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

use of magic number, what does 9 signify
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/41#pullrequestreview-5087816493" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good job on using different java files for each methods
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 88. TOH ..HEAN `@siewhean` (8 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/16#discussion_r3920587045" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

"parts" naming can be clearer, you can consider labelling it like "deadline"
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/16#discussion_r3920600011" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good job on creating methods for the respective tasks. It makes it neater!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/16#pullrequestreview-5097264303" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good job on the code, everything looks good and I can't find much mistakes. Keep up the good work!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/23#discussion_r3920658935" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

You can consider separating the mark and unmark in case there may be changes to the method in the future.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/23#discussion_r3920676598" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

You can consider renaming "line" to "input" for example so that the reader knows that it refers to the user's input.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/23#discussion_r3920706156" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Check for array out of bounds first for taskCount in order to prevent errors. Make sure that the value for taskCounts and the size of the array is the same or lesser.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/23#discussion_r3920722955" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

After extracting the values, check for index out of bounds and input errors the user might have entered. If you do not check, there will be errors below where you just use the value of taskIndex within the array.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/23#pullrequestreview-5097341334" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 89. LAM ..UCAS `@M4ttL4m` (8 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/6#discussion_r3912830661" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Using a switch statement here could make your already readable code must cleaner
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/6#discussion_r3912866968" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Very clean looking code. Keep up with the consistency!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/6#discussion_r3912876692" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Good use of comments to bolster code clarity 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/6#pullrequestreview-5088090149" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/74#discussion_r3912618659" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

Consider using switch cases for user inputs
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/74#discussion_r3912638455" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

Awesome consistency in terms of indentations. 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/74#discussion_r3912703974" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

Clear comments that improves code readability
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/74#pullrequestreview-5087842885" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 90. FARI.. BIN `@shaheerfarid` (8 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3910350744" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Can try encapsulating or refactoring the code
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3910371258" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Can try adding the banner in a variable outside the main function to look more cleaner maybe
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#discussion_r3910374393" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

This seems fine. Nice!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/9#pullrequestreview-5085174176" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/53#discussion_r3910278297" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

I like how you made the main function so concise. Good job 
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/53#discussion_r3910316217" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

private is safer and more encapsulated, but then subclasses cannot directly access those fields. You would need getters/setters so maybe you can add it as a protected variable?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/53#discussion_r3910324961" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

was final necessary?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/53#pullrequestreview-5085095919" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED

Good job!
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 91. EETH.. JIE `@Eethanzyj` (6 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/47#discussion_r3910753288" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

s there a reason for using a literal 100 here? Perhaps we could extract 100 into a private static final int MAX_TASKS = 100; constant at the top of the class so that changing the capacity in the future is easier and less error-prone.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/47#discussion_r3910773976" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Preposition names like from and to are concise, but perhaps more descriptive field names like fromDate / toDate or start / end would improve clarity across the class?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/47#discussion_r3910780560" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Using hardcoded numbers like 5 (for "mark ") and 7 (for "unmark ") works, but perhaps extracting these prefix lengths into constants or using regex parsing would make the command logic less error-prone if command names change?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/47#discussion_r3910794219" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Nice use of inheritance here!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/47#discussion_r3910795964" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

I like how toString() leverages super.toString() to append the type prefix while reusing the base task formatting!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/47#pullrequestreview-5085614428" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

Nice work, good application of OOP standards learnt from lectures!
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 92. GANG..THAM `@GauthamNandi` (7 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/28#pullrequestreview-5086131637" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

**Review Status:** COMMENTED

overall code quality is good, except for few hiccups in the coding standard here and there

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/64#discussion_r3911123527" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

many method names do not start with verbs

</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/64#discussion_r3911133498" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

case names do not require parentheses
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/64#discussion_r3911139300" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

many acronyms are not camel-cased
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/64#discussion_r3911141706" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

many variable names are descriptive enough
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/64#discussion_r3911146978" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

every class must be put in a package
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/64#pullrequestreview-5086059081" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED

good job overall
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 93. LI Y..I AN `@yarnieee` (6 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#discussion_r3911154910" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

HIIII YU HUI
maybe taking input should be a separate function instead of having everything in main?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#discussion_r3911177654" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

might be better for clarity to extract each subsequent action in the if-else block into its own function. like, if ... then addTask(), else if ... markDone(), else ..., etc etc
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#discussion_r3911184558" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

this is kind of a roundabout way of doing line.startsWith("mark");
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#discussion_r3911270748" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

by this logic I think this accepts some inputs that are not supposed to be valid
like
"mark1" -&gt; 1
"mark 1 1 1 2 2" -&gt; 11122
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#discussion_r3911281233" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

there's a lot of hardcoded values, maybe it's better to do something like store mark/unmark as a constant keyword, then just call KEYWORD.length() ?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#pullrequestreview-5086099644" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

hiii yu hui
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 94. LI R..CHEL `@rachelnwk` (7 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/19#discussion_r3921083605" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

taskList.length is already set to 100, so you should use taskCount instead
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/19#discussion_r3921090411" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

i like the name of your chatbot
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/19#pullrequestreview-5097811240" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/20#discussion_r3920864925" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

good job implementing the coding standards skill into your repo!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/20#discussion_r3920899370" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

I like how you used variables for the prefixes, making it easy to change in the future if necessary
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/20#discussion_r3920940810" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

nice job implementing the ui-test plan
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/20#pullrequestreview-5097569423" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 95. LAM ..TING `@yt0812` (5 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3920627861" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

good use of comments
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3922965945" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

arrowhead style code avoided, good
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3923000805" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

code structure is good
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#discussion_r3923026102" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

nice structure
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/54#pullrequestreview-5097307779" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 96. PENG..OHAO `@bohao12` (6 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/19#discussion_r3943668280" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Consider encapsulating task-tracking logic into a dedicated class such as a TaskList
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/19#discussion_r3943669192" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Good defensive handling for non-integer inputs when parsing task indexes
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/19#pullrequestreview-5125052579" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/103#discussion_r3920738616" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

directing indexing parseint into task[task number -1] might crash on invalid input. Change to tasknumber&lt;1 when bigger than taskcount
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/103#discussion_r3920746388" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

There is an extra semicolon in this line
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/103#pullrequestreview-5097437616" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall, the code easy to read for the most part, but there are few bugs that might course the progamme to crash
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 97. MAND..UMAR `@neil0618` (6 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/30#discussion_r3911129033" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Missing package declaration, Wallis.java not in a package.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/30#discussion_r3911132938" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Missing package declaration, Todo.java not in a package.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/30#discussion_r3911138864" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Missing package declaration, Event.java not in a package.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/30#discussion_r3911142059" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Missing package declaration, Deadline.java not in a package.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/30#pullrequestreview-5086065862" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall well done! Only package declaration is the main issue.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/76#pullrequestreview-5086130588" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED

Code quality is great!
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 98. REYA..AWAZ `@FawazRM23` (5 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/61#discussion_r3911602742" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

I love the detailing of the banner too!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/61#discussion_r3911619185" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Extracting into a method of its own should be considered, might be helpful when recalling the bot
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/61#discussion_r3911644463" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Should it be named as Clanker instead to follow pascal case?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/61#discussion_r3931787103" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Could the unused line variable be removed?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/61#pullrequestreview-5086628389" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 99. YANG..CHEN `@zechby` (9 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#discussion_r3920840119" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Very extensive javdocs, but consider if it is necessary for simple methods like this? Consider this for other simple methods as well.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#discussion_r3920861812" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

All comments are in third person and present tense. Very consistent througout the document. Good stuff.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#discussion_r3920877778" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Defaults to adding a todo, is this a good idea?
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#discussion_r3920880251" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

Clear method names throughout the file! Good job.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#pullrequestreview-5097542374" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#pullrequestreview-5097566338" expanded>
<div slot="header">

**6 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#pullrequestreview-5097582846" expanded>
<div slot="header">

**7 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#pullrequestreview-5097585536" expanded>
<div slot="header">

**8 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/17#pullrequestreview-5097588526" expanded>
<div slot="header">

**9 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall very clean code, consider less verbose commenting?
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 100. GABR..SOON `@GabrielYuSP` (4 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/46#discussion_r3920598994" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

I like how clean this code is, good job!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/46#discussion_r3920609518" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

Perhaps you might want to add a try + catch here, as trying to mark/unmark a non-existent task will crash the program.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/46#discussion_r3920612037" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

Private boolean name marked doesn't follow Java Coding Standards, perhaps you might want to renamed to isMarked?


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/46#pullrequestreview-5097276985" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 101. NATH..QUAN `@NUS-Nbnq` (5 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#discussion_r3911606712" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

- doesn't affect functionality, but why does this fire only when line doesn't equal "bye"? This will skip if "bye" and the outer loop then terminates, but this check feels like it should be a guard clause at the scanner, rather than down here before executing additional code.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/22#pullrequestreview-5086633753" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/50#discussion_r3911536249" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

- Good job being consistent with constants and no magic numbers
- function splitting and helpers look good.
- Personal opinion: when editing the task array could it be done through another helper function? Repeating the code each time feels prime for taskcount to get desynced
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/50#discussion_r3911537161" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

- Should toString include the "[X]" component? It feels like that should be handled by the output side instead of within the task object itself
- otherwise LGTM
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/50#pullrequestreview-5086550429" expanded>
<div slot="header">

**5 :fas-comment:**
</div>

**Review Status:** COMMENTED

Overall looks great, most of the comments are my own nitpicks. 

All the Best
NUS-Nbnq
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 102. CHUA..GHAO `@jinghaochua` (4 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/60#pullrequestreview-5097293432" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

**Review Status:** COMMENTED

Can try to split responsibilities into different classes?
            ├── GLaDOS.java
            ├── Task.java
            ├── TaskList.java
            └── Ui.java
But good job!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/108#discussion_r3920732392" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

main() handles many different responsibilities, consider extracting the command-handling logic into seperate methods to improve readability.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/108#pullrequestreview-5097374228" expanded>
<div slot="header">

**3 :fas-comment:**
</div>

**Review Status:** COMMENTED

The code is generally well-organised, with clear variable names, consistent formatting. However, the main() method handles too many responsibilities, including command parsing, task creation, and UI output. These responsibilities could be separated into methods or classes such as Ui and Parser to improve readability.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/108#pullrequestreview-5097430228" expanded>
<div slot="header">

**4 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 103. JEAN..XUAN `@jeanetteong` (2 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#discussion_r3911380598" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

separator can be in all caps since its a constant variable
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/13#pullrequestreview-5086369775" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 104. NAGP..DVIK `@adviknagpal15` (2 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#discussion_r3911577571" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

Good work here. Code follows all the coding standards
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/10#pullrequestreview-5086599879" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

**Review Status:** COMMENTED


</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 105. BEAL.. JIE `@Bealng` (2 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/2#pullrequestreview-5097297941" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

**Review Status:** COMMENTED

Nice use of a lowercase package name clammy, which follows the Java coding standard for package naming and keeps the project classes properly organised.
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/93#pullrequestreview-5097366126" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

**Review Status:** COMMENTED

Could by be renamed to something more descriptive such as deadline or dueDate? This would make the purpose of the field clearer when reading the code.
</panel>

</panel>

<panel type="info"  collapsed>
<div slot="header">

### 106. SUA ..SAAC `@Kiddiewinkie` (0 comments)
</div>

n/a
</panel>

<panel type="info"  collapsed>
<div slot="header">

### 107. TAN ..IANG `@yongxiang22` (0 comments)
</div>

n/a
</panel>

<panel type="info"  collapsed>
<div slot="header">

### 108. ATHA..REGE `@Atharva005` (0 comments)
</div>

n/a
</panel>

<panel type="info"  collapsed>
<div slot="header">

### 109. WATT..NNAT `@PoonnatW` (0 comments)
</div>

n/a
</panel>

<panel type="info"  collapsed>
<div slot="header">

### 110. MOHA..SARI `@MohamedFarsat` (0 comments)
</div>

n/a
</panel>

<panel type="info"  collapsed>
<div slot="header">

### 111. PENU..JALI `@HammerHead-os` (2 comments)
</div>


<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/105#pullrequestreview-5125843838" expanded>
<div slot="header">

**1 :fas-comment:**
</div>

**Review Status:** COMMENTED

Consider extracting this command parsing logic into a separate `Parser` class or dedicated methods to follow the Single Responsibility Principle and keep your main execution loop clean.

Amazing code otherwise!!
</panel>

<panel  popup-url="https://github.com/NUS-CS2113-AY2627-S1/ip/pull/111#pullrequestreview-5125840799" expanded>
<div slot="header">

**2 :fas-comment:**
</div>

**Review Status:** COMMENTED

Consider using encapsulation or a collection (like ArrayList&lt;Task>) instead of a raw array with a manual taskCount counter. This would make managing tasks more dynamic and avoid potential ArrayIndexOutOfBoundsException if the user adds more than the fixed array size allows.
</panel>

</panel>
