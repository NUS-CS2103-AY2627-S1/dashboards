%%[This page was last updated on ==2026-11-06 @19:31==]%%


<panel type="info"  collapsed>
<div slot="header">

### 1. CHAN..HENG `@chancheese` (**39** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/21#discussion_r4250700776" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

No issues, good javadoc, clean and consistent
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/20#discussion_r4250751009" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

small observation, just this will be clear enough

/**
 * Returns BalanceCommand instance
 */
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/43#discussion_r4339069820" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

loaded amounts skip Parser.MAX_AMOUNT, so editing finnus.txt can sneak in stuff like 99999999999. cap it here

'''suggestion
            if (amount.signum() &lt;= 0 || amount.compareTo(finnus.parser.Parser.MAX_AMOUNT) > 0) ``{``
                throw new IllegalArgumentException("Transaction amount must be positive and within the limit");
'''
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/43#discussion_r4339069871" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

same for rates vs Parser.MAX_RATE

'''suggestion
        if (CurrencyRates.BASE_CURRENCY.equals(code) || rate == null || rate.signum() &lt;= 0
                || rate.compareTo(finnus.parser.Parser.MAX_RATE) > 0) ``{``
            throw new IllegalArgumentException("Rate must be positive, within the limit and use a foreign currency");
'''
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/43#discussion_r4339069881" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

and opening balance

'''suggestion
        if (amount.signum() &lt; 0 || amount.compareTo(finnus.parser.Parser.MAX_AMOUNT) > 0 || records.hasOpening) ``{``
            throw new IllegalArgumentException("Out-of-range or duplicate opening balance");
'''
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/50#discussion_r4380031257" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

`Setup.java` still calls this as public and expects `BigDecimal`, so it no longer compiles. Keep it `public` and switch `Setup` to `Money`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/50#discussion_r4380031273" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

`OpeningBalanceCommand` isn't imported (compile error), and nothing calls this method because `opening` is setup-only. I'd remove it.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/50#discussion_r4380031281" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Unused imports: `ArrayList`, `List`, `BigDecimal`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/50#discussion_r4380031291" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This checks `value` instead of `other`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/50#discussion_r4380031297" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

A `long` can't be null, so this check can go.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/50#discussion_r4380031305" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The sign comes from the unrounded value, so `-0.004` prints as `-$0.00`. Round first, then take the sign.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/50#discussion_r4380031315" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

`LedgerSnapshot` prints this limit as `1000000`. Could both use `Money.MAX_AMOUNT.format()`?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/50#discussion_r4380031324" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could be `getSignedAmount().formatWithSign()`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4426057779" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This file was mostly written by me and yong hen (lololol), so please remove the whole-file `nkyjStar` tag. The tags on `BalanceCommand` and `Money` are unrelated to history too, so they could go in a separate PR.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4426057793" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

`getBalance()` was written by me in aab0caa (you refactored it to `Money` later). Please drop this tag.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4426057803" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Case handling is inconsistent: `N/2` works in history mode, but `history N/2` is rejected by the parser. Please make both behave the same way.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4426057817" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nit: if an allowance falls due here, it's added after the first page prints, so every number on screen is off by one. You could credit allowances before `execute()` for history. It's rare, so this is optional.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4426057825" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This lifeline exists from the top of the diagram. Please use `create` so the object appears at `new HistoryCommand(2, 2)`, as in `RecentSequenceDiagram`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4426057832" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

There's no `Ui --> History: return` after `showMessage` here or in the other two calls. The `stop` call is also missing `activate`/`deactivate`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4426057838" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The X should come after `historyView = null`, since that's when the object stops being referenced.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4426057844" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

`ui`, `transactions` and `historyView` appear as attributes and also as associations, so please show them only once. Associations also need arrowheads (`-->`), as in the other team diagrams.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4426057848" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This is composition (`*--`) here but a plain association in the Money diagram (#94). Please use one form for both. `CategoryClassDiagram` uses `*-->`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4426057854" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

#94 also renumbers these figures, so whichever PR merges second needs its figure numbers and the "Figure N's saving sequence" reference checked again.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4426057859" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nit: could this be an `MT-14` row in the table above, to match the other manual tests?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/94#discussion_r4426058405" expanded>
<div slot="header">

**25 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

`transactions`, `openingBalance`, `amount` and `value` appear as attributes and also as associations, so please show them only once. Associations also need arrowheads (`-->`), as in the other team diagrams.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/94#discussion_r4426058418" expanded>
<div slot="header">

**26 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

`Money implements Comparable&lt;Money>`, which is missing here.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/94#discussion_r4426058430" expanded>
<div slot="header">

**27 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

#92 also renumbers these figures, so whichever PR merges second needs its figure numbers checked again.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/109#discussion_r4436930081" expanded>
<div slot="header">

**28 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Checkstyle fails here (DeclarationOrder): the static constant needs to go above the `transactions` instance field.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/109#discussion_r4436930084" expanded>
<div slot="header">

**29 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

RepoSense needs the GitHub username: `nabijonzzz`, not `Nabijon Nazarov`. Just help him edit it 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/109#discussion_r4436930087" expanded>
<div slot="header">

**30 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Small one: most of this Javadoc (the summary and `@param today`) is mine per blame, so could the `chancheese` tag start before the `/**` instead?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/110#discussion_r4436930176" expanded>
<div slot="header">

**31 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The thresholds can only be set here during first-run setup, so anyone who has already set up can never use them. And if the allowance is added later with `allowance`, the percentage can't be set. #107 says user-determined, so I think this needs a command (e.g. `alert`) or a prompt inside `allowance`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/110#discussion_r4436930182" expanded>
<div slot="header">

**32 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Since `balance == opening` counts as safe, every user's first withdrawal triggers this alert (opening 100, `withdraw 1` prompts). The edited tests had to add deposits just to avoid it. Maybe skip this check while there are no withdrawals yet?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/110#discussion_r4436930185" expanded>
<div slot="header">

**33 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Checkstyle fails: this line is 122 characters, and the limit is 120.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/110#discussion_r4436930188" expanded>
<div slot="header">

**34 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The `@@author lololol8484` block above closes with `@@author`, so this paragraph (mine) has no author tag now. Could it end with `&lt;!-- @@author chancheese -->` instead?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/121#discussion_r4445538721" expanded>
<div slot="header">

**35 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This skips #110's spending-alert prompts, which are in `Setup.run()`. Please call `run()` instead.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/121#discussion_r4445538735" expanded>
<div slot="header">

**36 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This changes when the allowance is credited, which isn't part of #120. Please split it out or mention it in the PR body.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/121#discussion_r4445538741" expanded>
<div slot="header">

**37 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

These lines are inside my `@@author chancheese` tag. Please tag them as yours.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/121#discussion_r4445538749" expanded>
<div slot="header">

**38 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Raising a withdrawal's amount here skips the spending alerts.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/142#discussion_r4451035460" expanded>
<div slot="header">

**39 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Testers can't run on a fixed date, so dropped "run on 5 Oct 2026" (it also contradicted "up to today"). Also fixed the `Allowance added:` formatting, kept the restart check, and applied the same fix to MT-13.

'''suggestion
| MT-12 | Save file with `ALLOWANCE\|5\|500\|\|2026-08-05` | Launch, then enter `recent`. | One `Allowance added:` line for each 5th of the month from 5 Sep 2026 up to today; restarting adds nothing more. |
| MT-13 | Save file with `ALLOWANCE\|5\|60000\|JPY\|2026-08-05` and no JPY rate | Launch, then enter `rate JPY 120`. | A warning at startup; right after the rate is set, one allowance is added for each 5th of the month from 5 Sep 2026 up to today. |
'''
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/57#discussion_r4391109259" expanded>
<div slot="header">

**40 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in da1f6e5, thanks!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/57#discussion_r4391109649" expanded>
<div slot="header">

**41 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in da1f6e5, thanks!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/57#discussion_r4391110033" expanded>
<div slot="header">

**42 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in da1f6e5, thanks!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/57#discussion_r4396577269" expanded>
<div slot="header">

**43 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

yep will change to a variable called `sgd`  instead of a value
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/101#discussion_r4438619480" expanded>
<div slot="header">

**44 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Good point, added the reason to the Money section and linked it here. Thanks!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/112#discussion_r4443737676" expanded>
<div slot="header">

**45 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

alright will do
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/21#issuecomment-6129200222" expanded>
<div slot="header">

**46 :octicon-comment:** %%(other comment)%%
</div>

Proper naming, pretty clean code, LGTM.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/20#issuecomment-6129435122" expanded>
<div slot="header">

**47 :octicon-comment:** %%(other comment)%%
</div>

Well written code! Other then the javadoc, LGTM.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/47#issuecomment-6361481675" expanded>
<div slot="header">

**48 :octicon-comment:** %%(other comment)%%
</div>

Changes to the `opening` command will require changes to DG too
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/57#issuecomment-6440474852" expanded>
<div slot="header">

**49 :octicon-comment:** %%(other comment)%%
</div>

Do review #55, merge that first then merge #57.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/76#issuecomment-6494116021" expanded>
<div slot="header">

**50 :octicon-comment:** %%(other comment)%%
</div>

Checked all six new diagrams and the DG text against the current code on master. They match the actual behaviour

The PNGs for the new diagrams aren't committed. 
- `ArchitectureDiagram.png`
- `CommandExecutionSequenceDiagram.png`
- `CommandClassDiagram.png`
- `StorageClassDiagram.png`
- `AutomaticSaveSequenceDiagram.png`
- `StorageRecoveryActivityDiagram.png`

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/79#issuecomment-6500302115" expanded>
<div slot="header">

**51 :octicon-comment:** %%(other comment)%%
</div>

Small heads-up: #77 adds the updated `help` output to the UG, which still shows `category add NAME or list`. Whichever of #77 / #79 is merged second, please update that row to `category [NAME]` so the UG matches.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/100#issuecomment-6527105095" expanded>
<div slot="header">

**52 :octicon-comment:** %%(other comment)%%
</div>

@nkyjStar This is both our diagrams, do check carefully, i basically fix what the peer review said... 

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/103#issuecomment-6562263079" expanded>
<div slot="header">

**53 :octicon-comment:** %%(other comment)%%
</div>

> Looks good!
> 
> One small note, find displays the total amount spent when filtering by category (because this inherently means filtering away all deposits and leaving only withdrawals), but when filtering by description only (meaning both deposits and withdrawals are allowed), find does not display the total amount spent. Perhaps this could be included as well for the user's convenience?
> 
> Also, perhaps we could add filtering by currency and filtering by start and end date? (if time allows)

Added Received/Spent totals for all searches (category searches show only Spent), thanks! Leaving currency/date filters out for this one.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/122#issuecomment-6583914885" expanded>
<div slot="header">

**54 :octicon-comment:** %%(other comment)%%
</div>

Closing: #121 already fixes #117 (and the #116 ordering), and this PR would conflict with it.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 2. LEE ..LING `@peilingggg` (**37** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/65#discussion_r4349142407" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The validation covers malformed values, duplicate prefixes, and integer overflow well. 
Could we consider handling an empty value separately? For example, `check-shortfall cal/` could display “Missing value after cal/.” This might help users understand whether they forgot to enter a value or entered an invalid number.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/65#discussion_r4349149280" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good coverage of independent daily comparisons and preservation of the existing plan and groceries. 
Could we also add a test where both days have shortfalls in different nutrients, such as a calorie deficit on Day 1 and a protein deficit on Day 2? This would help verify that deficit lines are correctly reported for later days too.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/88#discussion_r4392319532" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we also mention that saved daily targets are preserved in the reset confirmation and help text? The User Guide explains this clearly, but users reading only the CLI output may be unsure whether their set-targets settings remain available.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/95#discussion_r4411735669" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we correct the activation bars in the alt fragments? In set-targets, both parser activations end in the invalid-input branch, leaving the successful parsing steps without their corresponding activations. Similarly, the planner activation in generate-plan ends in the failure branch before the success return is drawn. Could we restructure these fragments, or separate the success and failure scenarios, so each activation matches its call and return?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/95#discussion_r4411740089" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we correct the activation bars in the alt fragments? In set-targets, both parser activations end in the invalid-input branch, leaving the successful parsing steps without their corresponding activations. Similarly, the planner activation in generate-plan ends in the failure branch before the success return is drawn. Could we restructure these fragments, or separate the success and failure scenarios, so each activation matches its call and return?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/95#discussion_r4411745750" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we adjust the confirmationPrompt activation in the invalid-index branch? It currently extends below the throws MishMashException return into the other branch. This makes the method appear to continue executing after it has thrown.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/95#discussion_r4411822968" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we increase the spacing between the classes and reposition the association labels in Figure 1? The regenerated diagram has shrunk from 700 × 420 to 306 × 193, crowding the multiplicities and role names around Recipe. The -recipes and -foodInfo labels are particularly difficult to distinguish from nearby arrows and labels.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/97#discussion_r4413821646" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we change “Plan replaced or reset” to explicitly refer to successful generate-plan and reset-plan commands? A successful set-diet repair also replaces the plan, but regenerates an existing grocery snapshot, so view-list would display the updated groceries instead of missing-list guidance. Could we make the same clarification in the manual verification instructions below?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/108#discussion_r4432364130" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we update the affected grocery and nutrition diagrams, including their SVGs, to reflect PlannedMeal and the new generateForPlan flow? The prose describes portion scaling correctly, but the diagrams still show the previous recipe-based implementation.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/108#discussion_r4432366181" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we attach the adjust-portion usage to execution-time errors too? An out-of-range day or meal currently prints the entire command list. Showing only this command’s format would make recovery clearer and stay consistent with ViewPlanCommand.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/108#discussion_r4432371605" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we make the feedback status explicit instead of deriving it from class names and the "No " prefix? For example, failed dietary repair currently receives [DONE] despite clearing the plan. An explicit success/note/warning status would make the formatting more reliable.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/108#discussion_r4432374600" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we add a multi-day test where the same recipe appears on different days, then adjust only one occurrence? It would also help to test adjustment followed by set-diet, confirming that compatible days retain their portion counts and regenerated groceries use those counts.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/110#discussion_r4432436189" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Keeping this command connected only to `DietarySettings` is a good design choice. It makes the intended scope clear and prevents it from accidentally clearing the active plan, groceries, targets, or meal records. The separate feedback for an already unrestricted profile also makes repeated execution clear to the user.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/110#discussion_r4432438831" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we first assert that `generate-plan d/1` fails while the vegan restriction is active, then clear the restrictions and verify that generation succeeds? This would demonstrate the before-and-after behaviour directly and ensure the test also catches a regression where generation ignores dietary restrictions altogether.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/110#discussion_r4432440812" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we populate and assert the generation request and grocery snapshot in this test too? Its name promises preservation of all planning state, but it currently checks only the dietary profile and plan reference. Starting with a profile containing a named diet, avoided category, and excluded ingredient would also verify that invalid arguments preserve the complete profile.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/110#discussion_r4432450386" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we handle the food classification of customized ingredients explicitly? A recipe declared with `food/none` can currently be customized to contain Chicken while a vegan diet is active: the category checks still inspect the original recipe’s tags, and Chicken is accepted unless separately excluded by name.

The documented use of source classifications explains this behaviour, but it leaves the dietary check unable to validate the replacement ingredients. Could we require an updated declaration or reject customizations whose category compatibility cannot be established while these restrictions are active?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/110#discussion_r4432455748" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we attach the `customize-meal` usage to these execution-time exceptions, including the dietary-conflict error? Without specific usage, `MishMash.displayError()` prints the syntax for every command. Showing the relevant command format would make recovery clearer and remain consistent with the parser’s error handling. The same improvement applies to `AdjustPortionCommand`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/114#discussion_r4434181175" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we also check that the other two recipes remain unchanged and that the edited recipe retains its original nutrition and ingredients? The current assertions verify the updated name and recipe count, but would still pass if the edit accidentally changed unrelated recipes or omitted fields.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/114#discussion_r4434182292" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

> Could we assert the complete expected output here, including the day heading and absence of shortfalls for nutrients without targets? Checking only the calorie substring could miss additional incorrect deficit lines when assertions are disabled.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/114#discussion_r4434183702" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we locate the specific “continuing without file logging” record and assert its level and exception together? Currently, the message check searches all records while the exception check assumes the warning is first. Matching the record would keep this test stable if startup logging is reordered.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/114#discussion_r4434188588" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we add a comment explaining that this test directly calls a private method to check its assertion? If the method is renamed or its parameters change, this test will need updating even if the application still behaves correctly.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/114#discussion_r4434192051" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good isolation here: loading a separate copy of the target class allows its assertions to be disabled without changing assertion settings for the rest of the suite. Sharing dependencies with the parent loader also lets the command tests continue using the existing model objects and Command interface.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/116#discussion_r4434201143" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we remember when EOF is received and return an empty Optional for subsequent reads? If the user presses Ctrl+D during confirmation, the action is cancelled, but the application then calls readCommand() again. Since EOF is not remembered, JLine can prompt for another command instead of ending the session as described in the User Guide.

A test where the reader returns EOF followed by another command would help verify that no further input is consumed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/116#discussion_r4434204617" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we also check arguments after the cursor before suggesting a prefix? For example, in `generate-plan ca cal/1500`, completing `ca` still suggests `cal/`, even though it is already present later in the command.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/116#discussion_r4434206354" expanded>
<div slot="header">

**25 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we write out the expected command names in this test? Currently, the test finds command names in the same way as the completer. If both miss a command, the test could still pass.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/116#discussion_r4434208174" expanded>
<div slot="header">

**26 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we add a session test for pressing Ctrl+C during reset confirmation? It should check that the reset is cancelled, the plan and grocery list stay unchanged, and the user can enter another command.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/116#discussion_r4434209499" expanded>
<div slot="header">

**27 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good job closing the terminal when editor setup fails before switching to plain input. Keeping both errors also helps with debugging if closing the terminal fails too.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/121#discussion_r4436161536" expanded>
<div slot="header">

**28 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we use a separate flag to indicate whether a command changed data? Currently, autosave depends on the message status being DONE or WARNING. A future command could change data but return another status, causing its changes to remain unsaved. An explicit flag would make this easier to maintain.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/121#discussion_r4436167115" expanded>
<div slot="header">

**29 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we also test a failure when replacing the primary save file? This test makes the backup path unusable, so saving stops before it reaches the primary file. Testing a failure after the backup is written would help confirm that the previous data can still be recovered.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/121#discussion_r4436171584" expanded>
<div slot="header">

**30 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good job validating the new save data before changing the existing files. This helps prevent invalid application data from replacing a working save. Using the same validation for saving and loading also helps ensure that saved data can be restored.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/121#discussion_r4436173786" expanded>
<div slot="header">

**31 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good separation between damaged data and a failed upgrade. An older save may still be valid even if the upgraded file cannot be written. Keeping the original file unchanged in this case protects the user's data, and the migration-failure test checks this clearly.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/121#discussion_r4436175541" expanded>
<div slot="header">

**32 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This is a useful restart test. It checks that corrected dates and servings survive restarting the actual JAR, and that editing the source recipe does not change an already recorded meal. This covers the complete workflow beyond testing serialization alone.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/139#discussion_r4444797553" expanded>
<div slot="header">

**33 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we show this comparison as a note instead? hasSameTargets is a static method, but the arrow makes it look like a method called on the command object. Please update the SVG too.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/143#discussion_r4445326983" expanded>
<div slot="header">

**34 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could you regenerate and commit the SVGs for all three updated PlantUML diagrams? The DG displays the SVGs, so it still shows the old getTotals() call instead of getTotalsOn(date).
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/143#discussion_r4445340921" expanded>
<div slot="header">

**35 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could you update the DG to match these changes? Lines 906 and 2336 still describe a search limit of 5,000 combinations. Could you clarify that the generator now checks up to 1,000,000 combinations and keeps at most 5,000 matches? Also, could you remove getMeals() from the description at line 1567, since this PR removes that method?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/148#discussion_r4450198964" expanded>
<div slot="header">

**36 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we add a blank line before ## Appendix A: Product Scope and regenerate the PDF? With the documented Pandoc export, this currently appears as ordinary text instead of a heading, so the Appendix A link in the Contents does not work.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/148#discussion_r4450205844" expanded>
<div slot="header">

**37 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we also check internal links in the exported HTML? The current script accepts the Appendix A heading, but the PDF export misses it, so this problem passes verification.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/127#issuecomment-6571852614" expanded>
<div slot="header">

**38 :octicon-comment:** %%(other comment)%%
</div>

thank you Rixte and neil0618 for pointing out some overlooked details. i have addressed both reviews in the following commits :)
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/145#issuecomment-6583895363" expanded>
<div slot="header">

**39 :octicon-comment:** %%(other comment)%%
</div>

Refs #132
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 3. XAND.. LIM `@Xandurs` (**36** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/50#discussion_r4431544564" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

his stores the borrower as a 6th numbered field, but #51 (my log PR) makes everything after TAGS a named KEY=VALUE field so that the five v2.1 features don’t fight over column numbers. The two branches currently conflict in Game, GameDecoder, Parser, EditCommand and two test files. Worse, after a naive merge a line like Catan | 3 | 4 | | | sessions=2026-10-30@4 would be read as “lent to sessions=2026-10-30@4”. Could you switch to a named field, e.g. lent=Alice? It’s one entry in Game#getNamedFileFields() and one case in GameDecoder#decodeNamedField(...). Happy to pair on the rebase once #51 is merged.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/50#discussion_r4431546477" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

filterByPlayers is a general method, and filterByPlayersAndTime and countWithoutPlayTime both call it. It now also hides lent games, so its name no longer says what it does, and anyone who later needs “all games for N players” (e.g. #52’s /notplayedin, or #55’s difficulty filter) will get a surprise. Could you keep filterByPlayers unchanged and add something like filterAvailableByPlayers(count), or filter out lent games in the commands instead?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/50#discussion_r4431547783" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

These 4 lines are identical apart from the verb. Also, describeLeftOut is a helper living inside a command (LentCommand), so FilterCommand and PickCommand now depend on another command class. Could this become one method, e.g. GameList#describeLentLeftOut(playerCount, minutes, verb), or a small helper class? That also means #53 (unavailable games) can reuse it instead of adding a third copy.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/50#discussion_r4431548258" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

These 4 lines are identical apart from the verb. Also, describeLeftOut is a helper living inside a command (LentCommand), so FilterCommand and PickCommand now depend on another command class. Could this become one method, e.g. GameList#describeLentLeftOut(playerCount, minutes, verb), or a small helper class? That also means #53 (unavailable games) can reuse it instead of adding a third copy.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/50#discussion_r4431557992" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

1. Scope: #53 (Vishwak) is “mark a game unavailable (lent out, missing pieces, damaged) so it’s excluded from suggestions”, and this PR does exactly the “lent out” part, including leaving the game out of filter/pick. Can you and Vishwak agree on one model, e.g. #53 reuses your isLent() exclusion as a general isAvailable(), so we don’t end up with two parallel “leave out of suggestions” mechanisms? Your own v2.1 issue is #55 (complexity), so please also make sure that one is still on track.
2. Naming: LendCommand vs LentCommand, and lend vs lent, are one letter apart, which makes them easy to mix up when reading code and when typing commands. Maybe rename the list command to lentout / ListLentCommand, the way tags uses ListTagsCommand?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/50#discussion_r4431563162" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The tests themselves are thorough, especially the edit-keeps-borrower case and lend-then-return. But all 18 live in LendCommandTest, while the rest of the project uses one test class per class. Could you move them into ReturnCommandTest and LentCommandTest (new), and put the filter/pick/edit cases into the existing FilterCommand/PickCommand/EditCommand tests? Then someone changing PickCommand will find the lent-related tests where they’d expect them.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/59#discussion_r4436353283" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The weight has no upper limit, so a long-time favourite can crowd everything else out. A game rated +30/-0 has weight 31, so if the other 4 matches are unrated it gets picked about 89% of the time, and pick stops feeling random. Could we cap the weight (e.g. at 5) or use something like Math.log so each extra thumbs up counts for less? Happy to leave it as-is if this is intended, but then the UG could mention it.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/59#discussion_r4436355617" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

There’s no way to undo a mistaken rating. If I type rate 2 down instead of rate 3 down, game 2 keeps that thumbs down for good, since edit deliberately copies the ratings across and rate can only add. Maybe add rate INDEX clear, or a /ratings UP/DOWN field in edit? Otherwise the only fix is editing the data file by hand.

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/59#discussion_r4436356691" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The UG and Javadoc say this is for rating a game after playing it, but nothing checks that the game was ever played. Now that log exists, should rate show a gentle note (or refuse) when the game has no logged sessions? Not a blocker, just checking whether that’s intended.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/59#discussion_r4436356958" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good catch on the overflow. One suggestion: this rule is about Game’s data, but it’s enforced in the command, while Game#addThumbsUp only has an assert, and asserts are off when the app runs normally. Moving the check into Game (e.g. addThumbsUp() throwing a GameVaultException, or a canAddThumbsUp() method) would protect any future caller too, and keep RateCommand shorter.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/59#discussion_r4436359205" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Small wording issue: hasRatedGame is true for any rated game, even one whose weight is still 1 (e.g. +1/-1, or +2/-2). If every match has weight 1, the pick was fully even, but the message still says rated games were more or less likely. Checking game.getPickWeight() != 1.0 in hasRatedGame would make the note accurate
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/60#discussion_r4436363293" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This PR deletes the whole Loading the data file section (how Storage#load skips invalid lines, plus its design consideration). It looks like it was lost while resolving the merge conflict, since the pick section was added in its place. Could you restore it above or below the pick section?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/60#discussion_r4436364125" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Heads-up: once #59 is merged, pick no longer uses nextInt. It calls chooseWeighted(...), which uses nextDouble() and the rating weights, and #59 also leaves lent games out. Whichever PR merges second should update step 4 and the diagram, or the DG will describe the old behaviour.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/60#discussion_r4436365058" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

n the code, countWithoutPlayTime is only called when there’s a time limit (hasTimeLimit ? ... : 0), but the diagram shows it as always happening. Wrapping it in opt has time limit ... end would match the code, and the same applies to choosing filterByPlayersAndTime vs filterByPlayers.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/60#discussion_r4436365929" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The text (step 1) says parse calls parsePick, which calls splitByPrefixes and parsePositiveNumber, but the diagram jumps straight from parse to splitByPrefixes. Adding a P -&gt; P : parsePick(...) self-call, with the other two nested inside it, would make the diagram match the steps.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/60#discussion_r4436366989" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

“once play sessions are logged”: the log command is already merged (#58), so sessions are logged now. Maybe reword it to “pick could use the logged play sessions to avoid games the group played recently”, which also reads as a concrete next step.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/61#discussion_r4439074955" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice design. Adding the check to isAvailable() instead of to each command means filter and pick automatically skip unavailable games, with no changes needed there. Any future command that suggests games will get this for free too.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/61#discussion_r4439077670" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that the usage line, the error messages and the data-file decoding all come from the enum’s keywords(). Adding a third reason (e.g. loaned-out-for-repair) only needs one new line here, with no risk of the help text and the parser disagreeing.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/61#discussion_r4439089825" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

If the user forgets the prefix, e.g. unavailable 2 missing, the whole of 2 missing becomes the index, and the error says “INDEX should be a whole number, but was ‘2 missing’”, which is confusing. Could you check whether the preamble contains a space and, if so, say something like “Did you forget /reason? Format: unavailable INDEX /reason missing|damaged”?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/61#discussion_r4439091947" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

These two lines break the column alignment of the help list. Every other command word is padded to the same width, so the descriptions line up, but unavailable is longer. Maybe widen all the rows, or put the description on the next line, to keep the help output neat. The UG’s copy of the help output will need the same change, since the Javadoc says the two should stay in sync.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/61#discussion_r4439094515" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Small consistency point: most other commands that change a game (edit, rate) log the change at Level.FINE with a Logger. Adding one log line after storage.save(games) in both commands would match them and help with debugging.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/62#discussion_r4439155703" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice touch passing today in, here and in ListCommand(LocalDate today), instead of calling LocalDate.now() deep inside. It makes the “date in the past” and “overdue” checks testable with a fixed date, so the tests won’t start failing as the real date moves on.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/62#discussion_r4439158283" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good call checking due against from only after all the named fields are read. That keeps the named fields order-independent, so a hand-edited line with due=... before from=... still loads, while a due with no from is still caught.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/62#discussion_r4439161285" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Gifts are recorded with borrow 2 /from Bob (no /due), so giveback 2 on a gift says “Given back to Bob”, which doesn’t make sense for a gift. Maybe refuse giveback when there’s no due date (e.g. “Hive was a gift from Bob, so there’s nothing to give back”)? Or add a separate /gift flag so the command reads more naturally than “borrow”.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/62#discussion_r4439163325" expanded>
<div slot="header">

**25 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

After giveback, the game is physically gone, but it stays in the collection as a normal game, so filter and pick will keep suggesting it. The message does point to delete, but it’s easy to miss. Could giveback mark it unavailable, or ask whether to delete it? At least the UG could warn about this.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/62#discussion_r4439168284" expanded>
<div slot="header">

**26 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This changes the game first and only then checks whether anything changed. It works because re-recording the same values leaves the game as it was, but it reads like the error case modifies the game. Comparing first (e.g. game.hasLender() && game.getLender().equals(lender) && Objects.equals(game.getDueBack().orElse(null), dueBack)) and calling recordLender only after would make the intent clearer.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/65#discussion_r4443371995" expanded>
<div slot="header">

**27 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice that this follows the same rule as fitsTime: a game with no difficulty recorded never matches, plus a note saying how many were left out for that reason. The user can trust that every game shown really is the level they asked for, and filter and pick stay consistent with how play time already works.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/65#discussion_r4443376884" expanded>
<div slot="header">

**28 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good to see /diff none behave exactly like /time none, including the error when there’s nothing to remove. Users only have to learn one pattern for clearing a field, and the edited game keeps its difficulty when /diff isn’t given, so edit 1 /title ... can’t wipe it by accident.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/65#discussion_r4443381728" expanded>
<div slot="header">

**29 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I think games with no play time and no difficulty get counted twice. With filter 4 /time 45 /diff easy, such a game is already counted in “were left out because they have no play time recorded”, and !game.hasPlayTime() makes it count again in “were left out because they have no difficulty recorded”. The two notes then add up to more games than were actually left out. Dropping !game.hasPlayTime() || when there’s a time limit would fix it. Small naming nit too: unratedCount (line 279) could be noDifficultyCount, since “unrated” sounds like the thumbs up/down ratings.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/65#discussion_r4443385820" expanded>
<div slot="header">

**30 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This string repeats the enum values by hand, so adding a level (e.g. EXPERT) means remembering to update it too, or the error messages from Parser and GameDecoder go out of date. UnavailableReason#describeKeywords() and SortOrder#describeKeywords() build the same kind of text from values(). Doing the same here would keep all three enums consistent.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/65#discussion_r4443388869" expanded>
<div slot="header">

**31 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The (Difficulty) null cast is needed because PickCommand(int, int, Difficulty) and PickCommand(int, int, Random) are now ambiguous for null. That’s a sign the constructors are getting crowded, and FilterCommand now has 7 (lines 46–110). Not a blocker, but it might be worth having the old 2-argument constructors call the full one directly, or dropping ones that nothing calls any more, to cut down the overloads.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/67#discussion_r4444476983" expanded>
<div slot="header">

**32 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice. Keeping each game’s list number means unplayed then log 3 /players 4 works straight away, the same way find does. The comment explaining why is helpful too.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/67#discussion_r4444481629" expanded>
<div slot="header">

**33 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good reuse: the sessions are already kept oldest first by Game#addSession, and PlaySession#toString() gives 2026-10-30 (4 players), so history needs no sorting or formatting of its own. It’s also read-only and never saves, which is right for a viewing command.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/67#discussion_r4444485060" expanded>
<div slot="header">

**34 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Small consistency idea: list now shows last played 3 days ago using Game#describeLastPlayed(today). Adding that to the summary, e.g. “Played 2 times in total, most recently on 2026-10-30 (3 days ago).”, would match list and save the user doing the date maths. It would need today passed in the same way ListCommand does it, so tests can use a fixed date.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/67#discussion_r4444490979" expanded>
<div slot="header">

**35 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should lent-out or unavailable games be marked here? The Javadoc says this is so passed-over games “get a fair chance”, but if a never-played game is lent to Alice or has missing pieces, the group can’t play it tonight. Each line already shows (lent to Alice) or (unavailable: ...) through toString(), so maybe it’s enough to mention that in the UG. Or the count line could say how many of the unplayed games are available right now.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/67#discussion_r4444493288" expanded>
<div slot="header">

**36 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This is the same text as ListCommand.EMPTY_MESSAGE. Reusing that constant would keep the two in sync if the wording ever changes. Also, both new commands could log at Level.FINE like the other commands do, though since they don’t change anything, that’s optional.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/25#issuecomment-6333061980" expanded>
<div slot="header">

**37 :octicon-comment:** %%(other comment)%%
</div>

**Minor suggestions (non-blocking, can be a follow-up)**
1. `Storage.java` (class Javadoc): still says the file format is `TITLE | MIN | MAX`. Could add "optionally followed by `| TIME`".
2. `NO_PLAY_TIME = 0` is defined privately in both `Game` and `GameDecoder`. Consider making `Game.NO_PLAY_TIME` public and reusing it, so the two can't drift apart.
3. `splitByPrefixes` builds the regex with `String.join("|", prefixes)`. Fine for `/min`, `/max` and `/time`, but wrapping each prefix in `Pattern.quote(...)` would make it safe for any future prefix.
4. Prefixes are case-sensitive while command words aren't: `add Y /min 2 /max 3 /TIME 30` gives "MAX should be a whole number, but was '3 /TIME 30'", which is a bit confusing. Not new to this PR (same for `/min`/`/max`), so maybe worth a small issue for later.
5. Naming: the command uses `MINUTES` (`/time MINUTES`), while the data file uses `TIME`. Not a problem, just flagging in case you want one name throughout.

</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 4. GAN ..AYNA `@DaynaG3` (**36** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/29#discussion_r4271886754" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Great call using shadowJar here! This makes deployment so much cleaner since we only have to ship a single artifact now. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/29#discussion_r4271988243" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how you included test for both macOS/Linux and Windows OS, that is very helpful for the team
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/33#discussion_r4279359271" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

 Any reason inventory and sessions are created once as final fields rather than re-created per test? If any test mutates inventory or sessions then the suite can become order-dependent. Would you consider making those two fields non-final and initializing them in @BeforeEach so each test starts with a fresh state?

```
private Inventory inventory;
private SessionManager sessions;

@BeforeEach
void setUp() ``{``
  inventory = new Inventory();
  sessions = new SessionManager();
  ...
``}``
```

This would make tests more isolated and safer if tests are later run in parallel.


</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/33#discussion_r4279364096" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how you account for different variations of the help command format for testing. Good defensive programming!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/33#discussion_r4279429342" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Any reason these error messages are hard-coded in tests instead of using a public constant from Parser or Ui? If the messages are intentionally part of the public CLI contract, it might be helpful to reference the production constant so test and implementation stay in sync. Otherwise, small wording changes will require test edits.

'assertEquals(Parser.HELP_USAGE + "\n", execute("help me"));
'

If there’s no existing constant, would you consider adding one for messages that are part of the public API?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/31#discussion_r4279471306" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that you validate each field in the Contact constructor and document why fields may be null , it makes the class robust and self-explanatory.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/31#discussion_r4279480460" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that you keep console output separate from internal state and that you assert internal invariants after modifications.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/31#discussion_r4279486350" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should the success message include more of the contact (e.g., email) or is it deliberate to only show name and phone so messages stay compact?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/31#discussion_r4279505417" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how you added precise usage messages and centralized ADD_CONTACT_PREFIXES so the parser accepts only intended prefix orders.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/31#discussion_r4279513092" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how ContactManager is created in main and threaded into Parser — dependency is explicit and easy to extend.

Should ContactManager or other managers be passed to Parser via constructor injection instead of per-call argument, so Parser’s signature remains stable and dependencies are grouped?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/31#discussion_r4279521757" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

 I like the thorough test coverage — model + manager + parser + UI test plan coverage is excellent and should catch regressions.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/31#discussion_r4279539132" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that the parser tests include many malformed inputs and verify state is not mutated on errors.

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/43#discussion_r4344999244" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Would it better to add the image directly for viewing instead? 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/43#discussion_r4345008470" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how you listed the steps methodically 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/43#discussion_r4345011487" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

great writeup to describe the implementation for inventory management 😄 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347094816" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

"Would it be safer to guard against deadlineText == null before calling LocalDate.parse(...)? I like that the validation is centralised here, but as written a null value would fall through to a NullPointerException instead of the user-facing InvalidRequestDeadlineException, which makes the behavior less consistent for malformed input.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347104995" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we make this a little more defensive? If a status ever becomes empty or null before reaching this method, charAt(0) would throw unexpectedly while printing the list. Any reason this was kept as a direct index rather than validating the status earlier in markAs(...) and keeping the display path safe?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347120682" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that the index validation is split into a generic and a context-specific message. Could we check whether the wording here matches the project’s other index exceptions more closely, so the user sees a consistent pattern for both non-positive and out-of-range indices? It would make the error messages easier to reason about across commands.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347212961" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how the exception keeps the user-facing message in the constructor rather than hard-coding it elsewhere. Would it be worth centralizing these custom message strings in one place too, so the validation and the exception text stay perfectly in sync over time?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347217431" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like this very clear, user-facing message. It keeps the contract easy to understand for both the parser and the tests. Maybe we could also reuse the same phrasing in the command help text for consistency?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347232150" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Would it be clearer to separately distinguish between zero/negative quantities and malformed quantity strings at the parser layer? I like that the validation is here, but I wonder if the error feedback could be even more specific for the user when the issue is not the value itself but the way it was entered.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347238985" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Any reason this compares against LocalDate.now() directly instead of injecting a clock or date provider? It works well for the app’s current behavior, but a testable date source could make the deadline logic easier to verify and less dependent on the machine clock.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347248325" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that the parser keeps the validation near the command boundary. Could we consider validating the status earlier here as well, so the message path is consistent before it reaches RequestManager#markRequest?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347253269" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how the manager keeps the list sorted after each insertion. Could this be even more explicit by extracting the sorting step into a helper, so the ordering rules are easier to discover and reuse if more request operations are added later?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347259468" expanded>
<div slot="header">

**25 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This is a nice user-facing display format. Would it be worth extracting the status/shortage formatting into a helper method too, so the output logic stays easy to read and less likely to drift if the UI changes in the future?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347266266" expanded>
<div slot="header">

**26 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how this cleanly sums across categories without mutating inventory state. Maybe we could also add a quick comment on the intended semantics: this is intentionally read-only availability, not a reservation, which makes the request logic easier for future maintainers to follow.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347277965" expanded>
<div slot="header">

**27 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice job covering the logging side as well as the exception side. I like that the test verifies both the thrown exception and the emitted log message; it reads like a real regression guard rather than just a happy-path check.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347293349" expanded>
<div slot="header">

**28 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like the breadth of edge cases here, especially the malformed inputs and boundary conditions. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/48#discussion_r4349239304" expanded>
<div slot="header">

**29 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like the split between Parser, Session, and SessionManager, but could we clarify the ownership boundary a bit more? The current wording makes it sound like SessionManager both validates and constructs the session, while the implementation actually does validation in Session and the parser does syntax extraction. Would it be worth stating explicitly that Parser handles command interpretation, Session validates the domain object, and SessionManager enforces schedule-level rules?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/48#discussion_r4349263676" expanded>
<div slot="header">

**30 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how clear the lab scheduling section is. The responsibilities of Parser, Session, and SessionManager are easy to follow, and the separation makes the design feel very understandable.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/48#discussion_r4349266658" expanded>
<div slot="header">

**31 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how the walkthrough uses a concrete example with dates and commands. It makes the scheduling behavior much easier to reason about than a purely abstract description.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/77#discussion_r4436274846" expanded>
<div slot="header">

**32 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how this method checks the category first and then the item name before mutating stock. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/77#discussion_r4436276378" expanded>
<div slot="header">

**33 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that this method now takes a descriptive label instead of a boolean. That reads more clearly than the previous isBrokenStock pattern.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/77#discussion_r4436279755" expanded>
<div slot="header">

**34 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The prefix enforcement here is very explicit and easy to follow. I like how this keeps restock-i strict about n/ c/ q/ ordering. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/77#discussion_r4436283206" expanded>
<div slot="header">

**35 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how this change preserves the stored category/item spelling in the snapshot. That seems important for persistence and for keeping the UI consistent with list-i.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/77#discussion_r4436285791" expanded>
<div slot="header">

**36 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like the breadth of coverage here, especially the case-insensitive match and overflow assertions. Would it be worth adding one more explicit assertion that list-i still prints the original stored spelling after a rejected restock, to lock in the user-facing behavior beyond the raw inventory state?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4347437101" expanded>
<div slot="header">

**37 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks for the review. I also agree that the manager should focus on logic rather than printing; I’ll refactor it to return messages/results and keep output formatting in a separate layer.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4347443119" expanded>
<div slot="header">

**38 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks for pointing this out. I agree that the loan history should be immutable with respect to borrower details, so I’ll store the borrower information at creation time instead of keeping a live contact reference. This will prevent the loan record from becoming misleading later if the contact is changed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4349367585" expanded>
<div slot="header">

**39 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

No worries! Always happy to help make things better for the user 😀 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4349385608" expanded>
<div slot="header">

**40 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

That is a good point, I will add in the developer guide why I decided that this was a better implementation for the user.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4349408899" expanded>
<div slot="header">

**41 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks for pointing this out! I’ll replace the positional indices with descriptive constants matching the expected argument order. This will make the loan field mapping clearer while preserving the existing behavior. 🫡 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4349552876" expanded>
<div slot="header">

**42 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

this has been addressed here 91c20c0d1dc5de83ef761c03cde52dbb7f5da805 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4349568326" expanded>
<div slot="header">

**43 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

changes have been made in
f3ccc8a9ec585bd46d71a1b0cd5775c0a1e08938
393cf3448a33fd576a5d6168b8e7ca5411d3c8f3
a999fe134675a0e62d12738570fd901e71761ede
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#issuecomment-6337864554" expanded>
<div slot="header">

**44 :octicon-comment:** %%(other comment)%%
</div>

thanks for adding the image for the developer guide! much appreciated 🥳 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/77#issuecomment-6560167275" expanded>
<div slot="header">

**45 :octicon-comment:** %%(other comment)%%
</div>

This PR fixes a real usability bug in inventory management: previously, increasing stock on an existing item required deleting and re-adding the entry, which lost the item’s position and made the workflow fragile. The new restock-i command adds stock to an existing item without changing its stored name or category, while matching names and categories case-insensitively and rejecting missing entries cleanly.

The change is narrow and low-risk: it adds a dedicated command, preserves the existing duplicate-protection rules for new entries, validates malformed input and overflow cases, and updates the relevant docs and tests. This is a good bug fix with clear product value, solid coverage, and no broader behavioral drift, so it is suitable for approval.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 5. LOK ..IONG `@Lokwx` (**34** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/29#discussion_r4272180083" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like the variety of test cases that you put in, it really helps to improve the reliability of our application before it is shipped out! 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/29#discussion_r4272246373" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good job on adding a test for the year 2099! It might look like an obvious typo or edge case, but it's a solid check to ensure our date logic holds up against future inputs. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/30#discussion_r4272332605" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good job on making name and category final. It is a good use of defensive programming to prevent any accidental modifications to the variables. 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/30#discussion_r4272368614" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how detailed your error message is, it helps the user to see exactly what went wrong. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/31#discussion_r4278555480" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good job on making the string a constant, it makes it easy for us to debug the code. 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/34#discussion_r4307485174" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Sorting after adding the session means the list will always stay in chronological order, even if the user adds sessions randomly. Great job!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/34#discussion_r4307489965" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that you added this test case. Adding the sessions in a random order and checking their final positions makes sure that the sorting actually works. This is especially so if the user randomly types in the input values. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/34#discussion_r4307502692" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This error message is much clearer now because it shows the expected date format and gives an example. 

However, you can use a later example date like `16 September 2067`, since `16 September 2026` can be confusing if the user uses this application after 16 September 2026 and the error message might not be relevant by then.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/46#discussion_r4346364788" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice addition covering the empty-schedule state. I liked that you added the complete output, including the header, message, and closing divider as mandatory checks.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/46#discussion_r4346391653" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I liked that the test case you added checks whether added sessions are out of order. This helps to verify that the added sessions are in chronological ordering. 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/46#discussion_r4346404256" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like this edge case as it verifies the required empty-schedule output after the final session is deleted.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4346980508" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good job on adding the links to each header, it makes it easy for the user to go to the different headers. 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4349091613" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

When an item is deleted using `delete-i`, it is completely removed from the inventory. However, when a loan is returned, it recreates the item if its category is missing, even though the item may have been intentionally deleted. 

It might be better if the inventory tracks both the available quantity and the quantity that is currently on loan. This would help to prevent unintentional deletion of loaned items. 🥳 🥳 🎊 🎊  
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4349199813" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

It would be better if these magic numbers are replaced with named constants. This would improve readability for developers new to the codebase and make future modifications easier and less error-prone. 🎉🥳🎉 

However, i like how well your variables are named and how structured the code is, it is quite easy for me to read and understand the code. 😆 

Good Job!!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/48#discussion_r4349266696" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how detailed the sequence diagram is. It clearly illustrates the interactions between classes such as Parser and SessionManager, including the functions being called and their relationships with one another. It also shows the callback functions, making it easier for readers like me to understand the code flow just by referring to the diagram. 🥳🎉🎉
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/48#discussion_r4349305803" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like this idea. However, maintaining a separate copy may lead to additional memory usage, which might not be ideal when handling large amounts of data. Nevertheless, we can explore ways to further improve and optimize this approach. 😆 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4349443297" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

@DaynaG3 Sounds great! I will leave the edits to you 🫡 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4349480107" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

😆 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4360242509" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could `delete-b` follow the same index-error pattern as the other features? Right now `delete-b 0`, `delete-b abc`, and integer overflow all return the generic usage message, while an out-of-range index is rejected by `BrokenItemManager` with a different message. A dedicated `InvalidBrokenItemIndexException` with `Broken-item index must be a positive integer.` and `Broken-item index N is invalid. There are M broken-item report(s).` would make the command consistent and let tests assert exact messages.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4360250072" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Passing `null` here means an `add-b` sent through the six-argument overload reaches `handleBrokenItem`, throws `IllegalStateException`, and is converted by the outer `RuntimeException` boundary into the generic unexpected-error message. Is that the intended contract? Consider making the seven-argument overload the only public entry point, or explicitly rejecting broken-item commands when the manager is absent.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4360250340" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

If we introduce that exception, this branch could throw it with `brokenItems.size()`. As written, `There are 1 broken-item reports` is grammatically off and differs from the `Session`, `Contact`, `Loan`, and `Request` index messages.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4360250593" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This helper only checks that the response is nonblank, isn't a success, and isn't the generic runtime error, so a wrong validation message would still pass. Since the error wording is part of this feature's UX, could these cases assert exact messages or expected substrings, as `ParserRequestTest` does? The out-of-range `delete-b` case currently uses this helper too.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4360250945" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

If the index messages are aligned, update this row to the new wording and add the non-positive case (`Broken-item index must be a positive integer.`). The current row only covers out-of-range and has the `There are 1 broken-item reports` grammar.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4360251203" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The two explanatory lines under `Broken items` make `help` inconsistent with the other sections, which only list formats. Consider moving the deletion/date notes to the User Guide so `help` stays scannable.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4360289981" expanded>
<div slot="header">

**25 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Strong invariant here: asserting the exact stock delta after deduction, then appending the report only afterward, means a failed add cannot leave a report without its stock change. 👍
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4360290482" expanded>
<div slot="header">

**26 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good ordering in `deleteBrokenItem`: restore stock first and remove the report only after restoration succeeds, so overflow leaves the report available for retry. 👍
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4360290751" expanded>
<div slot="header">

**27 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Using object identity instead of a list index is the right call — renumbering or deleting other contacts cannot silently retarget a broken-item report. 👍
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4360291010" expanded>
<div slot="header">

**28 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Injecting a `Clock` for the future-date check keeps the boundary testable without sleeping or depending on the machine date. 👍
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4360291228" expanded>
<div slot="header">

**29 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Excellent cross-feature test: loans, broken reports, requests, and preparation all sharing one inventory is exactly where double-counting bugs hide. 👍
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4360291555" expanded>
<div slot="header">

**30 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice refactor to share restoration while preserving `LoanException` versus `BrokenItemException`; it avoids duplicating stock logic without changing loan behavior. 👍
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/56#discussion_r4384406112" expanded>
<div slot="header">

**31 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Step 4 uses `add-i n/Wire c/Components q/5` to raise stock from 15 to 20, but `add-i` rejects an existing name/category (`Item "Wire" already exists...`). The example cannot produce the table’s 20 available and no-shortfall state. Please use a valid stock-changing path, for example, set up a Wire loan earlier and return it, and update the Step 4 table row accordingly.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/57#discussion_r4384411602" expanded>
<div slot="header">

**32 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This tag has no closing `//@@author`, so it attributes the rest of `PreparationItem.java`. The same applies to `PreparationException.java`, `ParserPreparationTest.java`, and `PreparationTest.java`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/58#discussion_r4384416727" expanded>
<div slot="header">

**33 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Since #52 is now merged, broken units are a third location state: they are neither in inventory nor active loans. An item with all units broken disappears from `find-i` entirely, and a partially broken item shows fewer available units with no broken count. Should this PR include broken totals or status, or explicitly document that `find-i` currently covers only stock and loans?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/58#discussion_r4384416900" expanded>
<div slot="header">

**34 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The guide says `find-i` shows "where every unit is: in stock or on loan," but broken units are excluded after #52. Please either add a broken count or status, or reword this and call out the broken-item exclusion.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4357744203" expanded>
<div slot="header">

**35 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thank you for the feedback, it has been fixed in `b7ed607a`. 🥳 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4357759397" expanded>
<div slot="header">

**36 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

I agree with your point, I have made the code more defensive in `a7fbded0`. 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4357874208" expanded>
<div slot="header">

**37 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Updated in `a225e2c`, the message now uses recorded requests to match the context qualifier used by the other index errors. 🎊 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4357875041" expanded>
<div slot="header">

**38 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Edited in `cb3cc76` the deadline messages now live in InvalidRequestDeadlineException so validation and exception text use the same constants. 😆 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4357886207" expanded>
<div slot="header">

**39 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thank you for the feedback, it has been updated in `2eb0891` help now shows `mark-r INDEX STATUS` (prepared or fulfilled).
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4357895762" expanded>
<div slot="header">

**40 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Updated in `676dd82`, zero/negative now reports `Quantity must be greater than zero`, while malformed or out-of-range values keep Quantity must be a positive integer. 😃 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4357907438" expanded>
<div slot="header">

**41 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thank you for the feedback, the change is added in `60ce111`. Request now accepts an injected Clock for the today check, the public constructor uses the system clock and tests use a fixed clock. 😺 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4357912296" expanded>
<div slot="header">

**42 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

It is updated in `97f7bbe`. Parser now validates through Request.normalizeStatus(...) before calling the manager. 😹 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4357918742" expanded>
<div slot="header">

**43 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Good idea! The sorting step has been extracted into sortRequests() in `8b46a96`. 😃 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4357926539" expanded>
<div slot="header">

**44 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thank you for the feedback, the code has been extracted into formatShortage(...) in `cd2de63`. 😆 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4357955372" expanded>
<div slot="header">

**45 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added in `8da1d13`, the availability check is now explicitly documented as read-only. 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4357966633" expanded>
<div slot="header">

**46 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added in `dc932c7`, add-r and delete-r now print `Request list updated. Run list-r to see the latest order.` ✨ 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/23#issuecomment-6164273894" expanded>
<div slot="header">

**47 :octicon-comment:** %%(other comment)%%
</div>

Your assertions and logging follow the defensive programming requirement. Good job! 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/56#issuecomment-6431906318" expanded>
<div slot="header">

**48 :octicon-comment:** %%(other comment)%%
</div>

Strong expansion of the preparation section. Class responsibilities, the worked example, the `add-p` sequence diagram, failure paths, and design alternatives are all clear. The figure renumbering and PlantUML sources look consistent. There is one correctness issue in the walkthrough’s Step 4.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/57#issuecomment-6431921396" expanded>
<div slot="header">

**49 :octicon-comment:** %%(other comment)%%
</div>

Comments-only change, and the tags in `Parser` and `Inventory` are nicely bounded before teammate-owned code. One attribution question: several files open `//@@author J-unn-y` at the top with no closing `//@@author`, so RepoSense will attribute the rest of those files.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/58#issuecomment-6431936958" expanded>
<div slot="header">

**50 :octicon-comment:** %%(other comment)%%
</div>

The feature is well scoped, the `ItemFinder` and `ItemLookupEntry` separation is clean, and the 16 new tests plus `gradlew check` pass on the branch. The branch is currently conflicting with `master`, though. After rebasing, the parser call sites and tests will need the new `BrokenItemManager` argument, and the text UI test should be rerun.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/59#issuecomment-6431952975" expanded>
<div slot="header">

**51 :octicon-comment:** %%(other comment)%%
</div>

The portfolio page is clear, and the `yujun.md` to `j-unn-y.md` rename with the About Us link update is correct. Good job on the updates! 👍 
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 6. SAM ..NTHA `@Rixte` (**29** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/19#discussion_r4228238298" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Since forward slashes are intentionally excluded from names, this check looks correct. When adding your v1.0 part to the user guide, it might be good to explicitly state that forward slashes are not allowed in recipe or ingredient names.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/21#discussion_r4240356350" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The repeated ingredients are spread out, so it checks that quantities are combined correctly while keeping the original order. This is a good test thanks 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/21#discussion_r4240359505" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

There's good coverage here. This checks that generating another list doesn't affect later results and that the original ingredients stay unchanged.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/21#discussion_r4240360552" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Clearing the input afterwards is a useful check that the result is independent 👍  Testing both add and remove also covers the unmodifiable-list requirement.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/21#discussion_r4240361967" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Using compareTo makes sense here, since this ensures that quantities like 2 and 2.0 should count as equal 💯 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/34#discussion_r4318110743" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Maybe we could add a test to check that the recipe isn’t added if formatting fails? I think it would help catch any future changes that accidentally move the addition back before formatting.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/34#discussion_r4318133721" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice :) This helps to check that we keep the original cause while still showing the expected error message to the user. Really makes debugging easier.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/41#discussion_r4328605168" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good place for this assertion such that it checks that both random and targeted generation return the requested number of days. The message also makes it clear what went wrong, which is super helpful 💯 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/41#discussion_r4328621283" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Logging the days, recipe count, and whether targets were supplied should help when debugging generation issues. Nice use of the lambda to avoid building the message when FINE logging is off.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/41#discussion_r4328636324" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good coverage of all three parser changes. These checks make sure we keep the original cause while still giving users the error details and command usage.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/41#discussion_r4328639670" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice catch keeping the original exception here. It makes failures easier to trace in the logs without changing what the user sees.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/67#discussion_r4352064870" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Maybe you could consider regenerating `parsing.svg` to match the updated source. Both versions show the same behaviour though, so the change is up to you 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/74#discussion_r4366860051" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Please move the `@@author Rixte` tag below this section so RepoSense credits the new walkthrough to you.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/81#discussion_r4379559352" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This is good, helps to sort the values and show none when empty.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/81#discussion_r4379615781" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could you also add `view-diet` to the User Guide’s command table with a sample output? 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/81#discussion_r4379628183" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This is a good test for checking that the command reads the latest preferences. I think we could also test it with an existing meal plan and grocery list, then check that both stay unchanged after viewing.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/85#discussion_r4391816376" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Small accuracy nit: executeCommand also takes the shared parser. Could this read executeCommand(input, scanner, parser, book)? Please regenerate the SVG too.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/85#discussion_r4391840065" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Maybe you could consider splitting supplier lookup and warning formatting into separate diagrams. The current image is quite wide, making its text small when embedded in the guide.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/112#discussion_r4432752672" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Hmm I see that you chose to check that two consecutive executions return the same result. Could we compare the output against the expected dietary profile instead? I think this would make the test more meaningful.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/112#discussion_r4432780025" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Can it be said that every single repaired day has only three meals? It might not be easy to see any duplicate meal just by comparing sets, for a set is a unique collection where duplicates do not exist. The size assertion would be helpful in that case.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/112#discussion_r4432795816" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Great job on the recovery process after failure of a dietary change 👍 

Could we also assert that each generated day contains exactly three meals? As generating a set from the list will eliminate any duplicates, the assertion may still be valid even if duplicate meals are generated.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/134#discussion_r4442449031" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we clarify that this message applies when the log is non-empty but has no meals on the requested date? An entirely empty log still returns `No meals recorded yet.`, even when `date/` is supplied.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/134#discussion_r4442459660" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

👍 package-private visibility now matches `MealLookup.find` in the implementation.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/138#discussion_r4443858492" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we also test acquisition and cleanup failing together? With `failAcquisition = true` and `failClose = true`, I reproduced the cleanup error replacing the original acquisition error. Please retain the acquisition exception as the primary cause and attach the cleanup failure as suppressed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/138#discussion_r4443872190" expanded>
<div slot="header">

**25 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could `position(long)` and `truncate(long)` delegate the operation, then return `this`? They currently return the underlying channel, so chained calls bypass this wrapper and its injected failures. Returning the wrapper preserves the FileChannel contract.

Also applies to line 106
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/138#discussion_r4443881875" expanded>
<div slot="header">

**26 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Using SOURCEFILE is the right granularity for our per-file coverage requirement. It includes nested DTOs and helpers in their containing source file, so package averages cannot hide individual files below the target. Thanks for adding this!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/146#discussion_r4445909051" expanded>
<div slot="header">

**27 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we perhaps make this Reposense compatible? Thanks for helping us add the placeholder by the way!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/143#discussion_r4450021208" expanded>
<div slot="header">

**28 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The 3 SVGs were updated, and the sequence diagram now shows getTotalsOn(date).
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/143#discussion_r4450028112" expanded>
<div slot="header">

**29 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Yes I can confirm that both passages now specify up to 1,000,000 combinations checked and 5,000 matches retained, and the obsolete getMeals() reference was removed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/65#discussion_r4355885376" expanded>
<div slot="header">

**30 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks! Added this test in #68, covering a calorie deficit on Day 1 and a protein deficit on Day 2 to verify that each deficit appears under the correct day.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/65#discussion_r4355885478" expanded>
<div slot="header">

**31 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks for the suggestion! Addressed in #68: empty values now produce a specific message, such as Missing value after cal/., with tests covering all supported prefixes.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/88#discussion_r4434664963" expanded>
<div slot="header">

**32 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Updated the reset confirmation, success message, and help text to clarify that saved daily targets are preserved. Added tests for the confirmation and help wording. These are in #117 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/97#discussion_r4434666415" expanded>
<div slot="header">

**33 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Clarified that successful generate-plan and reset-plan commands remove the previous grocery snapshot, while a successful set-diet repair regenerates an existing snapshot. Updated the manual verification steps to cover both cases. I added this in #117 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/114#discussion_r4434672283" expanded>
<div slot="header">

**34 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added assertions that the edited recipe retains its original nutrition and ingredients in #117 , the other recipes remain unchanged, and the recipe count is preserved.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/114#discussion_r4434673222" expanded>
<div slot="header">

**35 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Updated the test in #117 to compare the complete expected output, including the day heading, so unexpected shortfall lines are caught.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/114#discussion_r4434673905" expanded>
<div slot="header">

**36 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

The test now locates the specific “continuing without file logging” record and checks its warning level and exception together. Updated in #117 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/114#discussion_r4434674798" expanded>
<div slot="header">

**37 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added a comment through PR #117 explaining why the test uses reflection and that it needs updating if the private formatter’s name or parameters change.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/issues/28#issuecomment-6149957289" expanded>
<div slot="header">

**38 :octicon-comment:** %%(other comment)%%
</div>

Issue closed along with PR #32 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/35#issuecomment-6285153671" expanded>
<div slot="header">

**39 :octicon-comment:** %%(other comment)%%
</div>

Closing to re-enable the pull_request workflow which stopped due to an automatic GitHub restriction on running workflows in this fork.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/35#issuecomment-6285161403" expanded>
<div slot="header">

**40 :octicon-comment:** %%(other comment)%%
</div>

Opening to re-enable the pull_request workflow which stopped due to an automatic GitHub restriction on running workflows in this fork. Note that this PR #35 already includes the code merged by PR #34, so its tests will exercise that code too.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/issues/42#issuecomment-6297135792" expanded>
<div slot="header">

**41 :octicon-comment:** %%(other comment)%%
</div>

Issue closed along with PR #40 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/82#issuecomment-6435780834" expanded>
<div slot="header">

**42 :octicon-comment:** %%(other comment)%%
</div>

Looks good overall. Meal recording stays separate from the meal plan, and recorded nutrition is preserved after recipe edits or deletion. Tests and Checkstyle pass with Java 25.

One follow-up: the UG/DG shows `Macro split` output that isn't implemented here. Please update the guides or add it in a follow-up.

No blocking issues found.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/83#issuecomment-6448016973" expanded>
<div slot="header">

**43 :octicon-comment:** %%(other comment)%%
</div>

Thanks for catching these 🙏 I added the defensive checks to catch unexpected values, but overlooked that they could end the whole session. My tests expected that behaviour too, so they missed the impact on users’ in-memory data.

I’ve fixed the null-message handling and made invalid command returns recoverable so the session can continue. I also restored startup failure logging, checked that usage prints only once, and removed the unused greeting method.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/93#issuecomment-6461831058" expanded>
<div slot="header">

**44 :octicon-comment:** %%(other comment)%%
</div>

Some suggested comments

**1. Fix partially renumbered figures** - `docs/DeveloperGuide.md`, lines 1173–1179 and 1242

Small numbering correction: “13a and 7b” should be “13a and 13b”, and “15a and 9b” should be “15a and 15b”. The image labels are already updated, so adjusting these references would keep the text consistent.

**2. Update the diagram maintenance instructions** - `docs/diagrams/dietary/README.md`, lines 31–33

This PR already includes the six SVGs and embeds them in the Developer Guide. Could we replace “No SVG files are included in this update” with instructions to regenerate and update the existing images? Keeping both the source links and rendered images would help future maintenance.

**3. Optional usability improvement** - `docs/UserGuide.md`, lines 184–186

The distinction between unclassified recipes and `food/none` is clearly explained. Could we also link to Editing a Recipe and show an example such as `edit-recipe 1 food/soy,legume`? This would help users classify recipes they have already added.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/101#issuecomment-6504280267" expanded>
<div slot="header">

**45 :octicon-comment:** %%(other comment)%%
</div>

> Could we preserve the links to other documents and PlantUML sources when exporting the DG PDF? For example, the setup link on page 1 is not clickable. Using absolute website or GitHub URLs during export should make these accessible.

Noted, I'll include a PDF of our setup guide as well for reference :)
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/127#issuecomment-6572143472" expanded>
<div slot="header">

**46 :octicon-comment:** %%(other comment)%%
</div>

> thank you Rixte and neil0618 for pointing out some overlooked details. i have addressed both reviews in the following commits :)

Thanks @peilingggg , I see that your latest commit contains both mine and @neil0618 's suggestions. @neil0618 once you verify that the changes have been made you can proceed to merge.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/130#issuecomment-6575904253" expanded>
<div slot="header">

**47 :octicon-comment:** %%(other comment)%%
</div>

> Went through the whole diff, nice cleanup. Checked the Parser switch (all constant labels, no dupes), that the HelpCommand split produces the same help text, that recoverInvalidPrimary matches the old recovery logic, and that the new JLine and session tests line up with JLineConsoleInput. Also ran a link and anchor check over docs/ and the README after the heading renames and nothing broke. The spelling changes are consistent across code, tests and guides. 

Thanks!

> Only nitpick: the DG Reset manual test (step 6) says EOF “ends the session”, but the UG now says interactive Ctrl+D at a confirmation returns to the prompt, so maybe say “piped or redirected EOF” there.

Made the change in my latest commit `[670c6a6](https://github.com/AY2627S1-CS2113-W13-4/tp/pull/130/commits/670c6a69b0a92d8a11ed6a6d71ea6f0b5dc6be94)`


</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/issues/133#issuecomment-6583100122" expanded>
<div slot="header">

**48 :octicon-comment:** %%(other comment)%%
</div>

Issue closed as fulfilled in #135, #137 and #138 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/150#issuecomment-6595846394" expanded>
<div slot="header">

**49 :octicon-comment:** %%(other comment)%%
</div>

[P2] Deleting DeveloperGuide.pdf breaks an existing link. The [diagram README still links to it](https://github.com/peilingggg/tp/blob/376a0194e16d5b9db04b13dc6f14ca4bb5cb5b65/docs/diagrams/README.md#L62). Running python docs/diagrams/verify.py against the PR produces missing link ../DeveloperGuide.pdf.

We can either restore the PDF, or update that reference if we don't want to keep the PDF versions on our repo.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 7. NEO ..YDEN `@nkyjStar` (**23** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/11#discussion_r4203559942" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Perhaps we can have another constructor for transactions with empty description?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/11#discussion_r4203771809" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Since the ExitCommand does not have a constructor, should we make it an abstract class instead? This declaration indicates it should not be instantiated. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/11#discussion_r4203905103" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should we repackage the project as "src/main/java/finnus" instead?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/11#discussion_r4204071208" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

While I understand where you are coming from, should we avoid adding such constraints since it is an assumption? We could use BigDecimal's ArithmeticException instead for values that are out of range.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/11#discussion_r4204086196" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

It seems like parser is doing a lot here. Should we extract relevant methods and attributes into a separate Deposit and Withdraw class, which extends Transaction, instead? 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/11#discussion_r4204252541" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should we refactor this code to make it more object oriented? We could do so by extracting into the methods throwOnEmptyText, throwOnInvalidValue.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/11#discussion_r4204387346" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should we adopt the exception handling practices mentioned in the link below? In particular, we could opt for more indicative exceptions that describe the cause, like IllegalArgumentException and IOException, instead of an umbrella exception handler.

[https://medium.com/@AlexanderObregon/effective-error-handling-in-java-strategies-and-best-practices-b64226c9970b](url)
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/11#discussion_r4204469016" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good tests!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/23#discussion_r4251646149" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Since the condition also checks for null currencyCode, perhaps a message that better describes the error would be "Invalid currency code"?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/28#discussion_r4258361545" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Is it FinNUS.jar or finnus.jar? The file name is the latter on my side.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/48#discussion_r4368133065" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Would it be good to assert that index &lt; transactions.size() here?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/49#discussion_r4368194371" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Perhaps you could consider filtering the CommandWord enum, passing the isAvailableAfterSetup() as a method reference? This way we can avoid checking the command again in the subsequent loop through the CommandWord enum
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/49#discussion_r4370259838" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Would it be cleaner to only set the opening balance after the user has confirmed it in Line 56? The application avoids persisting the opening balance since it is returned immediately. But it might be a more atomic setup if either confirmation succeeds and the balance changes, or setup fails and the ledger remains untouched.

'''suggestion
            Confirmation confirmation = confirmBalance(ui, amount);
            if (confirmation == Confirmation.INPUT_ENDED) ``{``
                return false;
            ``}``
            if (confirmation == Confirmation.CONFIRMED) ``{``
                LOGGER.info("First-run opening balance confirmed");
                new OpeningBalanceCommand(amount).execute(transactions, ui);
                assert transactions.getOpeningBalance().compareTo(amount) == 0
                    : "Setup must store the entered opening balance";
                return true;
            ``}``
'''
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/49#discussion_r4370284406" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

If the setup does not complete, would it be better if we did not leave the opening balance as a partially completed value? The test case does follow the implementation in Setup.java, however, so we would need to agree on that part first.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/55#discussion_r4389894146" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Adding `&lt;!-- @@author -->` breaks the link formatting here.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/55#discussion_r4390006897" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Might be better to be more specific here. Foreign transactions take in  2 extra values, but store 3 extra values in the saved ledgers.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/57#discussion_r4390846097" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Conversion happens earlier than what is written in the code [here](https://github.com/AY2627S1-CS2113-W13-2/tp/pull/57/changes#diff-0387f8e98bbc3d46ee6fa0c9e2b855a070c348cf9115bb4658d6caf8866d9c49R65-R80). `CurrencyRates#convert()` creates a `ForeignAmount` and calls `toSgd()` to check its SGD value before returning it. The diagram shows `toSgd()` only later, in the `Transaction` constructor. 

Also, it might be clearer to show a return arrow `ForeignAmount --> CurrencyRates` before `deactivate ForeignAmount` to make it clear that a ForeignAmount object is passed to `CurrencyRates`, which then passes it to `ForeignTransactionCommand`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/57#discussion_r4390846340" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The failure branch combines two different points of failure. A missing rate fails before `ForeignAmount` is created; an amount that rounds to zero or exceeds the limit fails after `toSgd()`. The generic `conversion fails` branch should show those separately, or limit itself explicitly to the missing-rate case.  
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/57#discussion_r4390874545" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

After a successful `add`, `FinNUS` detects the change and saves it. The diagram may reasonably omit that, but it might be more prudent for the introductory sentence to include persistence among the omitted details.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/57#discussion_r4391243940" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

There is some inconsistency in this section of the diagram. The diagram has shown `1100 JPY ` at a rate of `110` converts successfully to `$10.00`. That specific conversion cannot then fail because its SGD value is zero or over $1,000,000. Consider using a variable result until the success path, or make the range-error branch a separate example with values that trigger it.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/101#discussion_r4437393559" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Would the explanation be clearer if we explained the reason for setting a limit on the amount a user can input? 
For example, 

> Money.MAX_AMOUNT is used to limit the amount of money a user can input for any deposit or withdrawal as we find it unrealistic for students to have the ability, or need, to deposit or withdraw 1,000,000 in 1 transaction. Hence, we assume users to have input an incorrect value in such scenarios..

The paragraph could be included in the section on representing money. This line would then reference that paragraph.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/141#discussion_r4451087721" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Instead of using `DeleteCommand` as a participant, can we use `create` it here instead? Then `destroy` the command at the end when it is no longer referenced. We can take `HistoryCommand` as reference.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/141#discussion_r4451095711" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

We can add an activation bar here for Ui?

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/16#discussion_r4244708943" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Agreed, I'll add it to the .gitignore

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4437001888" expanded>
<div slot="header">

**25 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Oops lol
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/92#discussion_r4437009067" expanded>
<div slot="header">

**26 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Oops
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/20#issuecomment-6140654750" expanded>
<div slot="header">

**27 :octicon-comment:** %%(other comment)%%
</div>

> Heads-up: #22 also adds getBalance() to TransactionList, and its version includes the opening balance. To avoid a duplicate method / compile error, could we merge #22 first, then update this branch and reuse that getBalance()? Also "$" + balance prints $500 instead of 500.00 , S t r i n g . f o r m a t ( " %.2f", balance) would keep it consistent with the rest of the app.

Overwrote getBalance() and used setScale() to get a value with precision of 2 decimal places.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/50#issuecomment-6424951999" expanded>
<div slot="header">

**28 :octicon-comment:** %%(other comment)%%
</div>

Implemented the recommended changes. Rounding is performed before taking the sign, so -0.004 is displayed as $0.00 now.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/115#issuecomment-6583898170" expanded>
<div slot="header">

**29 :octicon-comment:** %%(other comment)%%
</div>

Done and updated the PR summary
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 8. LI Y..I AN `@yarnieee` (**22** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/14#discussion_r4230673802" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Great that you followed the command handling conventions of this project!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/14#discussion_r4230698075" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Perhaps the javadoc comment can be more descriptive regarding the checks that are being carried out?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/14#discussion_r4230701400" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/14#discussion_r4230709971" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like this change, very impactful
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/17#discussion_r4230770008" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/17#discussion_r4230812806" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Great work on updating the user guide! Very informative infromation on the user commands.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/17#discussion_r4230823719" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Great use of exceptions to catch common user input errors!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/15#discussion_r4230871068" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/15#discussion_r4230872531" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/15#discussion_r4230904838" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Perhaps this should be removed, as the other commands do not accept inputs in the format of "/id002", so it can be removed for the sake of coherence.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/15#discussion_r4230908431" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/15#discussion_r4230945778" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good that there is an error message for when the item with said ID is not found! Perhaps more detailed error messages should be added for the cases where the entered itemID is not a 3 digit numeric value (which is the expected format for the ID)?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/15#discussion_r4230956399" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

One potential issue is when the same item has been loaned out and returned multiple times, which means the ID appears multiple times in the Loan list. Is this program able to let the user choose which loan to delete?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/12#discussion_r4231008857" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/12#discussion_r4231054249" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Great code quality, but is isolated from the rest of the codebase. Will be good if the latest changes can be pulled, and this is added as a method to the EquipmentHandler class.

Will also be good if a javadoc comment was added.

Looking forward to seeing your latest changes, keep up the good work!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/22#discussion_r4240438865" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good coding practice to declare final attributes!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/22#discussion_r4240440568" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good that you added getter methods for the equipment class!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/22#discussion_r4240441530" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/22#discussion_r4240442190" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/22#discussion_r4240449020" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Perhaps input.startsWith("list ") may be redundant?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/23#discussion_r4240453744" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/15#discussion_r4245332173" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/65#discussion_r4334728065" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added damage enums.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/65#discussion_r4334831917" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Type-specific attributes are implemented in issue #61 
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 9. KAUS..JESH `@rktheg` (**21** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/18#discussion_r4236143327" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like the try catch block here for user input!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/18#discussion_r4236145176" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Solid change to match our product name!

The checkstyle flags this as a warning so maybe we can check on it and see if it needs renaming to like SnapTest
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/18#discussion_r4236147161" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Maybe there could be a couple of specific Loan Addition tests? For e.g. in test/java/seedu/snap/loan.


</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/18#discussion_r4236181931" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how you used the LocalDateTime class to implement this instead of manual parsing!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/31#discussion_r4260562957" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Love this change, testing is now more predictable!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/41#discussion_r4308045462" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Informative log info!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/41#discussion_r4308047624" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

nice job guarding against null items!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/73#discussion_r4350782753" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Agreed. Once a loan is returned, it should stay returned. Borrowing the equipment again should create a new loan record to preserve its history.

This can be addressed in #78, with a regression test checking that attempted reactivation is rejected without changing the loan status or equipment availability.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/119#discussion_r4389320542" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Borrower ID validation is consistent with loan creation. Good coverage of both aliases, boundary IDs, and malformed commands.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/119#discussion_r4389411842" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The filtering correctly excludes returned loans and other borrowers’ loans, while distinguishing unknown borrowers from those with no active loans.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/119#discussion_r4389418944" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Useful and detailed help description!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/119#discussion_r4389435358" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good coverage across parsing, filtering, and command integration, particularly verifying persisted data after restart and checking that queries leave saved files unchanged.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/127#discussion_r4389661034" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice defensive programming!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/127#discussion_r4389770680" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

ParsedCommand only stores the supplied values and has no validation that throws IllegalArgumentException. Could we remove this try-catch and return it directly? Work and outcome validation happens later in MaintenanceRecord.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/127#discussion_r4389800456" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we handle IllegalArgumentException separately from IOException? Invalid work/outcome values are validation failures, but this catch reports them as save failures. Separating them would make the user-facing error more accurate.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/127#discussion_r4389830598" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The immutable fields and validation look sensible. Since this records completed maintenance, should future dates be rejected, or are they intentionally allowed?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/127#discussion_r4389876107" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we add a test that records maintenance, deletes the equipment, and reuses its visible ID for a new item? This would verify that the old maintenance remains linked to the original physical identity, as required by #120.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/127#discussion_r4389881718" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we include data/maintenance.txt in the transfer instructions so users don’t leave their maintenance history behind?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/172#discussion_r4441915207" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

it says the configured clock is omitted, but the class diagram includes clock: Clock. Change this to say only the temporary collection and display utility are omitted.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/172#discussion_r4441924287" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

normalise and match exact command, the date assignment, and add loan to selected list are shown as self-method calls, although they are statements rather than actual methods. Notes or fewer internal steps would be more UML-accurate
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/184#discussion_r4445336545" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This duplicates the following sentence, and list loans is no longer the current command name. Could we remove this line and keep the existing loan-list wording below?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/30#discussion_r4326024553" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Noted, I will change it!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/30#discussion_r4326051208" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Makes sense. I will test every entry explicitly. Changes will be made in #39.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/39#discussion_r4326162775" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed in d2377bd. Equipment deletion is now rejected while an active loan exists for its Item ID, so that ID cannot be reused for replacement equipment. Returned loans do not block deletion. Added regression tests for active loans, returned loans, an older returned loan alongside a new active loan, and deletion after the loan record is removed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/39#discussion_r4326166049" expanded>
<div slot="header">

**25 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed in d2377bd. Names such as `USB id/card reader` are now supported, with regression tests for this case and multiple id/card-style fragments. Malformed and duplicate fields are still rejected. The User Guide now documents the reserved prefixes and the remaining restrictions on numeric or signed id/ text inside names.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/39#discussion_r4326167220" expanded>
<div slot="header">

**26 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Updated in d2377bd. The duplicate-ID error now uses "Item ID" to match the existing addition validation messages, and the affected test expectations have been updated. All 87 tests and Checkstyle passed locally with Java 25.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/180#discussion_r4446464319" expanded>
<div slot="header">

**27 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in commit 1cb1ca9. Removed the redundant second author marker; the single marker above the Javadoc now defines the contribution block.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/180#discussion_r4446466281" expanded>
<div slot="header">

**28 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in commit 1cb1ca9. Removed the broad rktheg start and end markers around the mixed-author method, so RepoSense now falls back to the existing line-level Git history and preserves each contributor's attribution.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/180#discussion_r4446555330" expanded>
<div slot="header">

**29 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in commit 029b250. I removed the broad rktheg override from EquipmentFilterTest and audited all newly tagged test and source regions. Mixed-author regions now use Git's line-level attribution; the remaining rktheg blocks contain only Kaushal-authored lines. Full Gradle check and shadowJar verification pass.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/30#issuecomment-6189011267" expanded>
<div slot="header">

**30 :octicon-comment:** %%(other comment)%%
</div>

Alright updated it. Thanks!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/57#issuecomment-6382318013" expanded>
<div slot="header">

**31 :octicon-comment:** %%(other comment)%%
</div>

> Currently, equipment availability is already integrated through #87, including persistence, return handling and deletion checks. Would it make sense to close this PR as superseded?
> 
> There are additional whitespace checks and tests here that are separate from the availability implementation. These improvements could be moved into a smaller PR and be reviewed independently.

Okay, I will close this PR.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/issues/44#issuecomment-6442484168" expanded>
<div slot="header">

**32 :octicon-comment:** %%(other comment)%%
</div>

Closed as required behaviour already present on master.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/161#issuecomment-6569922798" expanded>
<div slot="header">

**33 :octicon-comment:** %%(other comment)%%
</div>

Coordination note: PR #168 now intentionally excludes the v2.1 version and Quick Start wording and identifies #157 / this PR as the owner of that release-documentation scope. PR #168 does touch the User Guide and Developer Guide for the DG consistency review, so this draft should be updated or rebased onto final master after #168 merges, resolving only the overlapping documentation context. It should remain a draft until the v2.1 release is being prepared, as described here.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/issues/147#issuecomment-6569923830" expanded>
<div slot="header">

**34 :octicon-comment:** %%(other comment)%%
</div>

Addressed by PR #168. Its updated application architecture diagram includes MaintenanceHandler, MaintenanceStorage, and the maintenance data file, with the editable PlantUML source and rendered SVG kept together. Closing this review issue as tracked by that PR.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/issues/104#issuecomment-6569927662" expanded>
<div slot="header">

**35 :octicon-comment:** %%(other comment)%%
</div>

Status for the final audit: keep this issue open until final master contains the selected release work. The currently relevant open PRs are #161 (v2.1 guide/Quick Start wording), #162 (#154 EOF handling), #164 (#155 list validation), and #168 (DG consistency review). Run and close this audit only after the release scope is settled and those selected PRs have merged or been explicitly excluded. #149 and #150 have been deferred from v2.1, and parent #105 is complete.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/issues/157#issuecomment-6570192244" expanded>
<div slot="header">

**36 :octicon-comment:** %%(other comment)%%
</div>

## Suggested UG screenshots

Please consider adding these two screenshots while preparing the v2.1 guide:

1. **Quick Start terminal**
   - Place immediately after the documented java -jar snAp.jar launch command.
   - Show the welcome screen, compact help menu, and snAp > prompt.
   - Suggested file: docs/images/QuickStartTerminal.png.

2. **Loan assessment comparison**
   - Place near the end of **Comparing a loan's condition assessments: iew loan**, before the item-history section.
   - Show a returned loan with separate issue and return values for equipment type, condition, damage, serviceability, and remarks.
   - Suggested file: docs/images/LoanAssessmentComparison.png.
   - This documents the existing immutable issue/return-assessment behaviour; it does not claim implementation ownership.

The existing EquipmentWorkflow.svg already covers the representative equipment workflow, so another equipment screenshot is unnecessary.

Capture both images from the final v2.1 JAR in a clean writable folder. Use a consistent terminal size/theme, crop personal filesystem paths, keep text readable at UG width, and use descriptive linked-image alt text. Recheck the screenshots after the final release PRs merge so they match the shipped JAR exactly.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#issuecomment-6575880180" expanded>
<div slot="header">

**37 :octicon-comment:** %%(other comment)%%
</div>

Addressed the review findings in commit 6678a29:

- removed #168's stale save-on-end-of-input promise so #162 remains the sole implementation/documentation owner;
- corrected the loan-addition sequence so LoanHandler.findAvailableEquipment(...) calls EquipmentHandler.getEquipmentList();
- incorporated the complete #165 out:PrintStream, console-output note, return-arrow, and DG explanation with Amos attribution;
- regenerated and visually checked both SVGs.

Fresh Java 25 verification: 1,341 tests, both Checkstyle tasks, and shadowJar passed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/165#issuecomment-6575880767" expanded>
<div slot="header">

**38 :octicon-comment:** %%(other comment)%%
</div>

The remaining #148 changes from this PR have been incorporated into #168 at commit 6678a29, including the out:PrintStream notation, System.out explanation, console-output note, method-return arrows, regenerated SVG, and DG prose. Attribution to holsoma is preserved in the source/DG and #168 description.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#issuecomment-6576024473" expanded>
<div slot="header">

**39 :octicon-comment:** %%(other comment)%%
</div>

Addressed Rohita's scope comment in commit `6ce4652`:

- removed `OverdueLoanSequence.puml` and its rendered SVG from #168;
- removed the duplicate DG embed and diagram-index entry;
- removed the overdue-diagram claim from Kaushal's PPP;
- updated this PR's summary, checklist, attribution, and scope notes to identify #84 / PR #172 as the sole owner.

No remaining file or documentation reference in #168 points to the removed overdue diagram. PR #172 can merge first, after which #168 can be rebased onto the updated `master`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#issuecomment-6578594665" expanded>
<div slot="header">

**40 :octicon-comment:** %%(other comment)%%
</div>

Addressed all review comments in commit 1953b5c:

- Merged the latest \upstream/master\ (including PR #172).
- Renumbered the overdue-loan diagrams to **Figure 17** (class diagram) and **Figure 18** (sequence diagram) in \docs/DeveloperGuide.md\.
- In \EquipmentFilterSequence.puml\: replaced the \parse fields\ self-call with a note referencing \EquipmentFields.parse(...)\, and removed the unneeded \lt\ branch so \iewEquipment(matches)\ is called directly.
- In \ReturnSaveFailure.puml\: attributed \FileSnapshot.capture\ to \LoanStorage.FileSnapshot\, and represented exception wrapping as a note rather than a self-call.
- In \BackupRestoreSequence.puml\: restructured the \lt\ transaction block so live-file replacement, bundle clearing, and reload errors all cleanly flow to rollback.
- In \docs/team/rktheg.md\: separated the citations for the return sequence diagram (#166) and the object diagram (#168).
- Regenerated and visually inspected all SVGs.
- Local verification: all 1,343 tests, \checkstyleMain\, and \checkstyleTest\ passed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#issuecomment-6579638042" expanded>
<div slot="header">

**41 :octicon-comment:** %%(other comment)%%
</div>

Addressed the remaining review comments in commit 49b1dbc:

- Separated the use case extensions for \Return equipment with an assessment\ in \docs/DeveloperGuide.md\ so that validation failure leaves saved files and live state unchanged, while save failure attempts snapshot restoration.
- Updated \BackupRestoreSequence.puml\ and regenerated \BackupRestoreSequence.svg\ so that failures across transaction steps (file replacement failure or bundle-clearing / handler-reload failure) route directly into the common rollback loop.
- Corrected the figure cross-reference in \docs/DeveloperGuide.md\ (Figure 4 -&gt; Figure 5).
- Closed the RepoSense author tag in \LoanHandler.java\ before line 710.

Fresh verification on Java 25: all 1,343 tests, \checkstyleMain\, and \checkstyleTest\ pass.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/165#issuecomment-6582349924" expanded>
<div slot="header">

**42 :octicon-comment:** %%(other comment)%%
</div>

Closing as superseded by PR #168, which already incorporated this HelpSequence diagram fix and attribution into master.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/issues/104#issuecomment-6582542543" expanded>
<div slot="header">

**43 :octicon-comment:** %%(other comment)%%
</div>

Closing as completed: Help audit and documentation verification completed in merged PR #144.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/issues/105#issuecomment-6582544895" expanded>
<div slot="header">

**44 :octicon-comment:** %%(other comment)%%
</div>

Closing as completed: All child issues (#110 via PR #114, #111 via PR #137, and #112 via PR #140) have been merged and closed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/164#issuecomment-6582931538" expanded>
<div slot="header">

**45 :octicon-comment:** %%(other comment)%%
</div>

Closing as obsolete: Command standardisation in PR #170 (and PR #171) replaced overloaded 'list' with distinct commands ('eqm-list', 'loan-list', 'bundle-list'), which eliminates the ambiguous list fallback behavior.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/issues/155#issuecomment-6582933970" expanded>
<div slot="header">

**46 :octicon-comment:** %%(other comment)%%
</div>

Closing as resolved: With typed command standardisation (PR #170/PR #171 introducing 'eqm-list', 'loan-list', 'bundle-list'), ambiguous list query fallback has been eliminated.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/issues/167#issuecomment-6583247110" expanded>
<div slot="header">

**47 :octicon-comment:** %%(other comment)%%
</div>

Closing as not planned: Work in PR #169 was closed without merging following typed identifier and command standardisation integration.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/180#issuecomment-6586176530" expanded>
<div slot="header">

**48 :octicon-comment:** %%(other comment)%%
</div>

Addressed Rohita's P3 formatting comment in commit a0d0664. Restored the blank-line separation removed during the attribution cleanup in EqmManager, Equipment, EquipmentHandler, and LoanStorage. This is formatting-only; no attribution markers or program behaviour changed. Full Gradle check, Checkstyle, JaCoCo verification, and shadowJar build pass.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 10. REYA..AWAZ `@FawazRM23` (**21** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/40#discussion_r4356937714" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we reword “follows the same rule as stock”? Outside an inventory, find searches all inventories, while stock requires an inventory name. Describing find’s scope directly would make this clearer.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/41#discussion_r4357108511" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we handle nonnumeric minimums here too? Since min is a Double, a saved value that is invalid, "abc" text for instance, would throw a NumberFormatException, before isValidMin() runs, and crashes startup. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/41#discussion_r4357131738" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we maybe move these to the export section?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/46#discussion_r4385187082" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we save and restore the rejection reason too? After rejecting an order and restarting the app, the order still shows REJECTED, but its reason does not appear because it isn't stored in the CSV. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/46#discussion_r4385197984" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Was deleting this workflow intentional? Can we have a replacement for it since it runs our build, tests and style checks on Ubuntu, macOS and Windows?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/46#discussion_r4385205748" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we add CANCEL to both save lists here? Canceling an export restores stock and updates the order state, so it saves both inventories and orders. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/54#discussion_r4409678045" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we add transfer to the command summary and give it a User Guide section with examples? Could the approve/reject/cancel/deliver descriptions include transfers too?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/54#discussion_r4409705354" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we include TransferOrder as another subclass of Order and update the generated diagram?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/54#discussion_r4409800602" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we elaborate on “No stock is returned” for transfer orders here? When the destination inventory is deleted, its open transfers are canceled and the reserved stock is returned to the source inventory. Could we also mention that deletion is refused if those refunds would cause an item-type conflict?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/64#discussion_r4411795745" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we use case-sensitive comparison for the inventory filter, consistent with inventory lookup?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/64#discussion_r4411805509" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we make this page-count calculation safe from integer overflow? Using long arithmetic or an overflow-safe ceiling-division formula would avoid this. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/64#discussion_r4411814431" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could IndexedOrder live in a small shared record rather than inside OrderHandlers? Moving the record would let both classes share the data without depending on each other.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/64#discussion_r4412480715" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could you check whether the new IndexedOrder.java file was committed and pushed? Building the latest commit fails with cannot find symbol: class IndexedOrder, so the tests cannot run yet.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/64#discussion_r4412853556" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we remove the duplicate command-summary entries? Lines 653–676 repeat the commands listed immediately below them.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/75#discussion_r4442091592" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we handle name collisions across the inventory and order files together? If both `Shop` and ` Shop ` exist in the saved inventories, the second is skipped, but its orders are referenced to the retained `Shop`. 
For example: Lets say,
 - Shop has 10 pens.
- Shop has 3 pens, with 2 more pens reserved for a pending export.
When the app starts, both names become Shop, so it keeps the first inventory and skips the second as a duplicate.

However, it also changes the second inventory’s export order to say its source is Shop. Now that order points to the first inventory.

If you reject the export, the app returns its 2 reserved pens to that first inventory, increasing its stock from 10 to 12 rather than to the second inventory.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/75#discussion_r4442154130" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we reject saved names that become empty after cleaning? If an inventory name contains only quote characters, the inventory loader removes the quotes and skips it because the name is empty. However, the order loader returns the original name here, so an order pointing to that inventory still loads without a warning. Trying to deliver it then fails because the inventory does not exist.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/75#discussion_r4442599251" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we make sure the renamed order references are saved together with the inventory names? It correctly changes Shop to Shop (2) and updates its order. However, if we run inv add Warehouse, it would only save the inventories, leaving the old name in orders.csv. After restarting, the order points to Shop again, and rejecting it refunds stock into the wrong inventory. Could we also add a test for this?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/75#discussion_r4442668354" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we check isBlank() here rather than only isEmpty()? trim() leaves some Unicode whitespace. This may cause assertions to return errors.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/91#discussion_r4450164343" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we show the order being added to OrderHistory before returning result? The diagram ends when the ExportOrder is created, and reserveStock() adds that order to the history after reducing the stock. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/91#discussion_r4450170985" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we show getInventories() before new Inventory("Shop")? The code calls state.getInventories().add(new Inventory(name)), so it gets the inventory list before creating the new inventory. It is currrently reversed in the diagram.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/91#discussion_r4450183808" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we clarify that Order cannot be created directly because it is abstract? Its protected constructors allow subclasses to call them and the constructor access does not hinder creating an Order with no kind.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/21#discussion_r4226590116" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

I have made the changes, can you check?
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 11. LOH ..AMOS `@holsoma` (**20** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/65#discussion_r4334065113" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Issue #45 specifies type-specific attributes and separate damage enums for each equipment type. Currently, the subclasses only override `getType()` without introducing any distinct properties or behaviour.

Could we extend each subclass with its relevant attributes and damage enum?

For example:

'''java
public enum CameraDamage ``{``
    SENSOR_DAMAGE,
    SHUTTER_FAULT
``}``

private String sensorFormat;
private CameraDamage damage;

public CameraDamage getDamage() ``{``
    return damage;
``}``
'''

You can come with with a few attributes and enum values first for each equipment type first, and additions can be made in the future in needed. The constructors, equipment addition and listing functionality should be updated (if possible) to support these details.

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/65#discussion_r4334152531" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The current `master` includes duplicate equipment ID prevention and additional input validation that are absent from this branch.

When resolving merge conflicts, preserve these checks while integrating the subclass implementation.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/65#discussion_r4334187034" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Previously, `Equipment` supported arbitrary equipment types, but the new implementation restricts them to `Camera`, `Lens`, `Battery` and `Tripod`, which may cause a backwards compatibility issue. 

Not an issue for now since we have no existing equipment data. Supported types should be reflected in the User Guide and remain consistent across other PRs.

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/65#discussion_r4334204547" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The current tests verify that each subclass is instantiated correctly and inherits the common equipment attributes.

Could we also add tests for the type-specific attributes and damage enums once implemented?

For example, assuming the proposed CameraDamage enum and constructor are added:

''' java
@Test
void camera_storesDamageType() ``{``
    Camera camera = new Camera(
            "Canon EOS R10", "101", 8,
            "APS-C", Camera.CameraDamage.SENSOR_DAMAGE
    );

    assertEquals(
            Camera.CameraDamage.SENSOR_DAMAGE,
            camera.getDamage()
    );
``}``
'''
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/73#discussion_r4335065505" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Currently, setReturned(false) allows a previously returned loan to become active again if the associated equipment is available. 

Would it make sense if this was prevented entirely? Each loan should represent a single borrowing transaction, and subsequent borrowing should create a new loan record rather than reactivating an existing one. This would help maintain accurate loan history for Issue #53 as well.

This is not currently exposed through the CLI, but is intended as a safeguard against unintended state changes. This can be addressed in Issue #78.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/80#discussion_r4359897733" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Currently, the update flow moves directly from validation to changing the equipment object, but #59 saves the proposed details first. Perhaps you could include the save step and explain that a failed save leaves the original object unchanged. This would document the failure behaviour as well as the successful update.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/58#discussion_r4360044610" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good, keeping parsing and validation separate from matching makes each responsibility easier to understand and test. Invalid filter values are rejected before matching begins. This follows the separation of concerns principle.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/59#discussion_r4360210435" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Code from other members has been merged to master.

Currently, `saveUpdate` creates a new `Equipment` object, while `Equipment` is now abstract on master. Would it make sense to update this method for the existing equipment subclasses and preserve their specific fields? This would allow an update to retain details such as a camera’s sensor format.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/59#discussion_r4360235761" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Code from other members has been merged to master.

Currently, `updateDetails` changes the equipment type as a string, while master represents each type with a different subclass. Would it make sense to define how type changes should work before merging? For example, changing a camera to `type/lens` should either be rejected or explicitly handle replacing the object and its associated details.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/74#discussion_r4360852969" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Currently, the parser treats the first `remarks/` in the whole command as the remarks field. A previously valid command such as add `i/Camera remarks/adapter id/001 type/camera cond/1` is now rejected. An existing saved record with this name also prevents the equipment data from loading.
Would it make sense to look for `remarks/` only after the condition field and add a regression test for loading an existing record with this name? This would preserve previously accepted equipment names when remarks are introduced.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/74#discussion_r4360870802" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Currently, the tests check that remarks with 201 characters are rejected, but do not check that exactly 200 characters are accepted.

Would it make sense to add a successful case at 200 characters and verify that the remarks survive saving and loading? This would check both sides of the stated length limit.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/76#discussion_r4361337732" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Currently, the parser accepts `000`, but these assertions reject it. With assertions enabled, this produces an uncaught `AssertionError`, and previously saved loans with borrower ID `000` also fail to load.
Would it make sense to keep the parser and constructor rules consistent and reject invalid input before constructing the loan? This would prevent input from terminating the application and preserve previously accepted borrower records.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/76#discussion_r4361596294" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Currently, master prevents returned loans from being reactivated and removes their equipment references. This version only rejects reactivation when another loan owns the equipment.
Would it make sense to preserve master’s existing safeguards when resolving the conflicts? Issue #78 can still cover the return command and condition assessment, while this PR retains the protection already implemented.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/71#discussion_r4362233664" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Currently, deleting equipment leaves it in its bundle. After deleting the camera from a complete camera, battery and lens bundle, `list bundles` still displays the camera and reports `COMPLETE=true`.
Would it make sense to either prevent deletion while an item belongs to a bundle or remove it from the affected bundles and recalculate completion? This would keep bundle contents consistent with the inventory.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/71#discussion_r4362242937" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Currently, loan creation marks the equipment as loaned, but calling `setReturned(true)` on that loan does not release the equipment. The returned item is therefore still rejected by both `loan` and `add-to-bundle`.
Would it make sense to reuse the loan association and return handling already on master when resolving the conflicts? This would keep the loan record and equipment availability consistent while the return command remains part of #78.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/115#discussion_r4375061924" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Would it make sense to provide a way to remove saved bundle memberships?

Restoring memberships makes the existing equipment-deletion block permanent, because there is no command to remove equipment from a bundle or delete a bundle. 

Reproduced by adding item 001, creating a bundle, adding 001 to it, entering bye, restarting, then running `delete item/001`: it still reports `Cannot delete item ID 001 while it belongs to a bundle.` Previously restarting cleared the membership. 

Users therefore cannot retire a bundled item, including one later marked unserviceable, without editing saved files. 

The deletion section of the user guide also still describes the restriction as lasting only for the current session.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/116#discussion_r4375062302" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Would it make sense to route loan updates using the parser's whitespace rules?

These literal prefixes require exactly one space between `update` and `loan/`, although `LoanUpdate.parse` accepts multiple spaces and tabs. With an existing loan 001, `update  loan/001 b/007` and `update	loan/001 b/007` reach the equipment handler, print `Use a supported field prefix after update.`, and leave the borrower unchanged; the single-space form succeeds. Match the command boundary with whitespace-aware parsing and add an integration test for repeated spaces and tabs.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/115#discussion_r4379633281" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[P2] Save membership removals before allowing equipment deletion

Removal changes the live bundle and reports success, but bundles.txt is only saved by bye. Equipment deletion, however, is saved immediately. Starting with a saved bundle containing item 001, restart, run `remove-from-bundle id/001 001`, then `delete item/001`, and close the terminal before entering bye. On the next startup, equipment.txt no longer contains 001 while bundles.txt still references it. The app reports `Bundle 001 references missing equipment ID 001` and refuses every command. Reproduced on Java 25. Save the removal before allowing equipment deletion, and retain the membership if that save fails. Add a restart test after removal and deletion without an intervening bye; the current test calls bye and therefore misses this case.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/116#discussion_r4386666562" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Preserve the issue-condition snapshot in update proposals

This six-argument constructor sets issueConditionSnapshot to null. LoanHandler saves this proposal in place of the existing loan, so even `update loan/001 b/007` removes all issueType/issueCondition/issueDamage/issueRemarks fields from loans.txt.

Reproduced on Java 25: create an item with condition 4, issue loan 001, change only its borrower, then reload the saved data before a later save or bye. `view loan/001` changes from condition 4 to Not recorded. The live loan still retains the snapshot, which hides the loss during the current session. Pass the existing snapshot to the detached proposal when the equipment is unchanged, and add a restart test for borrower/date-only edits.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/116#discussion_r4388113525" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Changing a loan's equipment still keeps the old item's condition history. Reassigning a camera loan to tripod 002 makes `view loan/001` show item 002 with `Type: camera` and `Damage: SENSOR_DAMAGE`, even after restarting. Perhaps equipment changes could be handled separately so the old condition is not attributed to the replacement item.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/42#discussion_r4307615293" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed as suggested in [1920380](https://github.com/AY2627S1-CS2113-W13-1/tp/pull/42/commits/1920380436443a40a28d167467b4c07cac56fd21). I retained the team’s full MainTest, including the shared logging tests, and removed the overlapping startup test.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/42#discussion_r4307626286" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Yes, that was the intention. Removal runs regardless of whether assertions are enabled. The assertions only check that removal succeeded and that the inventory size decreased by one.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/42#discussion_r4307643439" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in [8146608](https://github.com/AY2627S1-CS2113-W13-1/tp/pull/42/commits/81466086bd6d334b60791c8c331b1ef899ba3b1e). The duplicate-ID deletion test now uses a separate fixture to create corrupted inventory, so it no longer relies on addEquipment accepting duplicate IDs. The command-manager test now uses distinct IDs with matching names.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/140#discussion_r4396122553" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in 762d850. Unknown help topics now use the shared error formatter and colour policy. Added regression checks for forced colour, NO_COLOR and TERM=dumb.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/73#issuecomment-6312267409" expanded>
<div slot="header">

**25 :octicon-comment:** %%(other comment)%%
</div>

The equipment availability tracking looks good overall. However, there is currently no CLI command to return equipment without deleting the associated loan record.

This will be addressed in a separate PR, which will introduce a `return` command with mandatory condition assessment. The implementation will:

* Mark the associated loan as returned while preserving its record for loan history.
* Record the equipment's condition, damage types and return remarks.
* Update equipment availability based on serviceability, ensuring unserviceable equipment cannot be loaned out.
* Prevent returned loans from being reactivated, requiring a new loan record for subsequent borrowing.

This will also support Issue #53 (viewing equipment loan history) by preserving return details.

PR #73 can be used as the foundation, with the complete return workflow implemented in a follow-up PR.

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/87#issuecomment-6363293630" expanded>
<div slot="header">

**26 :octicon-comment:** %%(other comment)%%
</div>

The code from this PR is already in master through merge commit f454107: https://github.com/AY2627S1-CS2113-W13-1/tp/commit/f4541074947055d0ab673625764ed08e27fe34af . Both PR #87 and PR #73 head commits are ancestors of master. GitHub did not update their merged status, and a REST merge retry returned HTTP 405. Closing this PR to reflect that its code has already been integrated.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/73#issuecomment-6363294346" expanded>
<div slot="header">

**27 :octicon-comment:** %%(other comment)%%
</div>

The code from this PR is already in master through merge commit f454107: https://github.com/AY2627S1-CS2113-W13-1/tp/commit/f4541074947055d0ab673625764ed08e27fe34af . Both PR #87 and PR #73 head commits are ancestors of master. GitHub did not update their merged status, and a REST merge retry returned HTTP 405. Closing this PR to reflect that its code has already been integrated.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/85#issuecomment-6365809323" expanded>
<div slot="header">

**28 :octicon-comment:** %%(other comment)%%
</div>

Passing a fixed reference date into isOverdue makes the planned tests independent of when they run. Checking loans due yesterday, today and tomorrow also tests the date boundary directly. These are good practices and are in line with the textbook's guidance. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/85#issuecomment-6365861803" expanded>
<div slot="header">

**29 :octicon-comment:** %%(other comment)%%
</div>

The `list overdue` command has not yet been implemented on the `master` branch at the time of merging. However, implementation is planned shortly, so this Developer Guide update has been included in advance.

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/58#issuecomment-6366054248" expanded>
<div slot="header">

**30 :octicon-comment:** %%(other comment)%%
</div>

LGTM. Conflict resolution should retain the equipment subclasses, availability checks and equipment details already on master.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/57#issuecomment-6366195716" expanded>
<div slot="header">

**31 :octicon-comment:** %%(other comment)%%
</div>

Currently, equipment availability is already integrated through #87, including persistence, return handling and deletion checks. Would it make sense to close this PR as superseded? 

There are additional whitespace checks and tests here that are separate from the availability implementation. These improvements could be moved into a smaller PR and be reviewed independently.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/94#issuecomment-6397121526" expanded>
<div slot="header">

**32 :octicon-comment:** %%(other comment)%%
</div>

@MatthewLeon888 The conflicts with the latest `master` are resolved in a79e812, preserving both loan history and optional-field behaviour. The diff contains only #55 changes; Java 25 checks and CI pass.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/95#issuecomment-6397253526" expanded>
<div slot="header">

**33 :octicon-comment:** %%(other comment)%%
</div>

@MatthewLeon888 The Developer Guide conflict with the latest `master` is resolved in 4fcecc7. The diff now contains only #56 and the documentation updates. Java 25 checks and CI pass.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/137#issuecomment-6448384792" expanded>
<div slot="header">

**34 :octicon-comment:** %%(other comment)%%
</div>

Thanks for the review. Addressed both comments and resolved the merge conflicts in 0845e20. Pipe characters are escaped with regression coverage. Replaced the subtype switch with indented type checks to satisfy the existing Checkstyle rules. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/136#issuecomment-6448557854" expanded>
<div slot="header">

**35 :octicon-comment:** %%(other comment)%%
</div>

Please resolve the merge conflicts with master and rerun CI.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/152#issuecomment-6495137263" expanded>
<div slot="header">

**36 :octicon-comment:** %%(other comment)%%
</div>

LGTM. Only documentation files are changed, and all CI checks pass.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 12. LEON.. WEI `@MatthewLeon888` (**19** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#discussion_r4368015809" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Please update docs/UserGuide.md before merging. This PR adds the user-facing list overdue command, but the User Guide does not document its format, displayed fields, or that returned and due-today loans are excluded. The Developer Guide alone is insufficient for end users.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#discussion_r4368016357" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Add a space after ``}`` (``}`` else if) to match the surrounding conditional branches.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#discussion_r4368017262" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

When there are no overdue loans, this branch returns before the INFO log at line 432. Please log Viewing 0 overdue loan(s) before returning so the valid zero-result case is also recorded, matching the logging behaviour described in the Developer Guide.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#discussion_r4368018383" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This test uses a due date at midnight only. Please add a case where the loan is due later on the reference date, such as 23:59, to confirm that overdue status is date-based and that all loans due today remain non-overdue.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#discussion_r4368019466" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

viewAllLoans() asserts that each stored loan is non-null before accessing it. Please add the same invariant assertion here before calling loan.isOverdue(referenceDate), so corrupted loan lists fail with a clear assertion message rather than an unhelpful NullPointerException.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#discussion_r4368020302" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Since this method explicitly rejects a null reference date with Objects.requireNonNull, please add an @throws NullPointerException entry to the Javadoc.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/100#discussion_r4370621607" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The User Guide says that a compatibility result is “reported”, but this PR only adds the `EquipmentCompatibility.compare(...)` API. I could not find a command that invokes it or displays the result.

Since bundle construction is a separate follow-up, please either reword this to describe the internal API or add the user-facing command if it is intended to be part of this PR.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/100#discussion_r4370623992" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

`Camera.getDetails()` manually builds the `mount/`, `thread/`, and `battery/` fields, while `EquipmentDetailFormatter` is already used by the other equipment subclasses.

Please use the shared formatter here as well, so formatting and persistence remain consistent across all equipment types.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/100#discussion_r4370630194" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Please add an integration test that saves compatible and incompatible equipment, reloads them through `EquipmentHandler`, and then compares the reloaded objects.

The current tests validate persistence and compatibility comparison separately, but not the complete persistence-to-comparison flow. Please also test that an incompatible attribute takes precedence over an unknown attribute, while compatible plus unknown produces `UNKNOWN`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/101#discussion_r4378019202" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The current test verifies that returnedCopy() retains the snapshot, but does not cover the full return-and-reloan flow. Please add an integration test that issues equipment, returns it with changed condition/damage/remarks, loans it again, and verifies that the original loan retains its original snapshot while the new loan records the updated condition after restart.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/101#discussion_r4378027616" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

A successful view of a legacy loan returns before the INFO log is written. Please log this path as well, perhaps with a message indicating that the issue condition was not recorded, so every successful view loan command is auditable.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/101#discussion_r4378040906" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Please add the same internal invariant assertions used by the other loan-query methods: verify numLoans == loans.size() before iteration and that each loan is non-null.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/187#discussion_r4446116088" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[P2] Test a truly canonical saved record

This test is labelled as canonical, but it writes the legacy add i/... format without the recordId/ and serviceable/ metadata. EquipmentStorage.load is expected to rewrite that format, so this does not verify that a genuine canonical record containing ID-like remarks is left byte-for-byte unchanged. Please create a canonical record through EquipmentHandler.addEquipment or write the full canonical format manually, then assert that the file contents are unchanged before and after loading.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/187#discussion_r4446116102" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[P2] Do not attribute the remaining tests to Matthew

This starts a MatthewLeon888 author block immediately before load_collidingLegacyAndCanonicalIds_rejectsFile, with no closing marker. The existing tests below were not all contributed by Matthew, so RepoSense will misattribute the rest of this file. Please close the Rohita block and add the correct author boundaries for the existing tests instead of opening a Matthew block here.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/180#discussion_r4446403815" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[P2] The addEquipment block is already marked with // @@author rktheg above its Javadoc at line 80. This second marker is redundant and may produce misleading RepoSense attribution. Please keep only one marker for this contribution block.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/180#discussion_r4446407358" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[P2] This marker attributes the entire hasActiveLoanForItem method to rktheg, although the method contains contributions from multiple authors. Please restrict the marker to only the lines contributed by rktheg and preserve the existing attribution for the remaining lines.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/183#discussion_r4447235343" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[P2] This marker attributes the existing `new EqmManager()` code to `yarnieee`, although it was already authored by another contributor. Please remove this author-marker pair or move it to code actually contributed by `yarnieee` to avoid inaccurate RepoSense attribution.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/183#discussion_r4447239939" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[P2] These markers attribute the existing `updateCompletionState()` call and `return true` statement to `yarnieee`, although both belong to the pre-existing bundle-removal implementation. Please remove these markers and tag only code actually contributed by `yarnieee`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/183#discussion_r4447336540" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[P2] This author-marker pair still attributes the existing updateCompletionState() call in restoreEquipment to yarnieee. This rollback implementation was already authored by another contributor. Please remove these markers as well; the previous fix correctly removed the same issue from removeEquipmentById.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/74#discussion_r4361182354" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed in commit `f029429`.

The parser now recognizes `remarks/` only when it appears after the `cond/` field. This preserves existing equipment names containing text such as `remarks/adapter`.

I also added regression tests for both command parsing and loading legacy saved records. The focused tests pass.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/74#discussion_r4361183475" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed in commit `56f0d1f`.

Added a persistence test using exactly 200 characters. It verifies that the value is accepted, saved to `equipment.txt`, reloaded, and preserved without modification.

The full project check passes.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/115#discussion_r4380325726" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed the persistence issue.

`remove-from-bundle` now saves the updated bundle membership before reporting success. If saving fails, the membership is rolled back in memory and the equipment remains protected from deletion.

I also updated the integration test to perform removal and equipment deletion without an intervening `bye`, then verify that the application restarts successfully with consistent `equipment.txt` and `bundles.txt` files. Added coverage for failed bundle saves and rollback behavior.

Full Gradle check, tests, and Checkstyle pass.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/116#discussion_r4387962285" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed this regression.

`Loan.updatedCopy(...)` now passes the existing `issueConditionSnapshot` into the updated loan, so borrower/date-only edits no longer remove the saved issue-condition details.

Added a regression test that creates a loan with condition, damage, and remarks, updates only the borrower, restarts the application, and verifies that all issue-condition details are preserved.

The focused loan-update tests and the complete Gradle clean check now pass.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/116#discussion_r4388225852" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed the equipment-reassignment regression.

Loan updates now preserve the existing snapshot when the equipment is unchanged, but capture the replacement equipment’s own condition when reassigned. The in-memory loan and persisted record are updated consistently.

Added regression coverage for both the current session and after restart, verifying that the original equipment’s type, damage and remarks are not attributed to the replacement item. All Gradle checks pass.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/118#discussion_r4388780903" expanded>
<div slot="header">

**25 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed in `0ab744f`.

Successful restores now clear the in-memory bundle state and persist the cleared state to `bundles.txt`. The bundle file is also included in the restore rollback snapshot, so failed bundle saves or reloads restore both the previous file contents and in-memory state.

Added a restart test where a persisted bundle references equipment absent from the restored backup.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/118#discussion_r4388787588" expanded>
<div slot="header">

**26 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed in 0ab744f.

The `restore` command is now handled before the startup-error guard, allowing a valid backup to repair malformed startup data. After a successful restore, the startup error is cleared and normal commands can be executed.

Added a test covering recovery from invalid startup data.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/118#discussion_r4388788182" expanded>
<div slot="header">

**27 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed in 0ab744f.

Added a deterministic failure-injection test that forces an error after the live files have been replaced. The test verifies that the original equipment, loan and sequence files, together with the in-memory equipment and loan state, are restored correctly.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/127#discussion_r4390732412" expanded>
<div slot="header">

**28 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thank you! The defensive loading and persistence checks have been retained.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/127#discussion_r4390738382" expanded>
<div slot="header">

**29 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed. Since ParsedCommand only stores the parsed values and does not perform validation that throws IllegalArgumentException, I removed the unnecessary try-catch block. Validation remains handled by MaintenanceRecord and the maintenance handler.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/127#discussion_r4390740887" expanded>
<div slot="header">

**30 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed. IllegalArgumentException is now handled separately from IOException. Invalid work or outcome values produce a validation error, while file-writing failures continue to produce a save error.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/127#discussion_r4390748423" expanded>
<div slot="header">

**31 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Future dates are now rejected because maintenance records represent completed work. The validation uses the application clock and is applied both when recording new maintenance and when loading saved records. Tests use a fixed clock to keep this behaviour deterministic.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/127#discussion_r4390750211" expanded>
<div slot="header">

**32 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed. I added a regression test that records maintenance, deletes the equipment, reuses its visible Item ID for a new item, and records maintenance again. The test verifies that both records retain different permanent equipment identities.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/127#discussion_r4390751821" expanded>
<div slot="header">

**33 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed. The transfer instructions now include data/maintenance.txt, ensuring that maintenance history is copied together with the other persistent records.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/184#discussion_r4445537437" expanded>
<div slot="header">

**34 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thank you for your comment. Issue resolved in commit b19f72c.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/issues/11#issuecomment-6084365320" expanded>
<div slot="header">

**35 :octicon-comment:** %%(other comment)%%
</div>

Feature not consistent with EquipmenHandler and LoanHandler. 

Updated specifications of features:

**To View All Active Loans**
Format: list loans
Example: list loans
Example output:
No. ITEM ID   | BORROWER ID   | ISSUE DATE            | DUE DATE
1    002         | 007                     | 2026-10-09T00:00 | 2026-10-11T00:00
2    011         | 007                     | 2026-10-09T00:00 | 2026-10-11T00:00

**To View All Equipment**
Format: list
Example: list
Example output:
No.   NAME                        | ID   | TYPE      | CONDITION
1      Canon G7X                | 001 | Camera | 8
2      Canon G7X Mark III   | 002 | Camera | 1
3      Canon Tripod             | 011 | Tripod   | 5
4      Canon Tripod             | 012 | Tripod   | 5
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/12#issuecomment-6084765747" expanded>
<div slot="header">

**36 :octicon-comment:** %%(other comment)%%
</div>

Will open new pull request to address comments.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/43#issuecomment-6309160359" expanded>
<div slot="header">

**37 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/74#issuecomment-6368369167" expanded>
<div slot="header">

**38 :octicon-comment:** %%(other comment)%%
</div>

Thanks for the review. Both requested changes have been addressed in separate commits:

- `f029429` fixes `remarks/` compatibility with existing equipment names and saved records.
- `56f0d1f` verifies the exact 200-character boundary through save and reload.

All tests and Checkstyle checks pass.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/92#issuecomment-6396315386" expanded>
<div slot="header">

**39 :octicon-comment:** %%(other comment)%%
</div>

Reviewed the return command, serviceability persistence, rollback handling, tests, assertions, logging, and documentation. The implementation preserves loan history, prevents unserviceable equipment from being reused, and keeps records unchanged when saving fails. All checks pass with 356 tests and no failures or skips. I found no blocking issues and approve this PR.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/118#issuecomment-6442177410" expanded>
<div slot="header">

**40 :octicon-comment:** %%(other comment)%%
</div>

Thank you for your review!

Addressed all requested restore-flow improvements in commit `0ab744f`.

The implementation now handles persisted bundles, startup-load recovery and transactional rollback. Added integration tests for persisted bundle cleanup after restart, restoring after startup failure, and failures occurring after live files have been replaced. The complete Gradle clean check passes.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/145#issuecomment-6461334254" expanded>
<div slot="header">

**41 :octicon-comment:** %%(other comment)%%
</div>

Reviewed the project portfolio against the repository history and referenced issues/PRs. The documented contributions, testing work, documentation updates, and review activities are clear and appropriately linked. All CI checks pass on Ubuntu, macOS, and Windows. Approving this PR.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 13. BHAO..NUSH `@SwaggyDaddy67` (**19** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/29#discussion_r4351386271" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that the untimed-game count was pulled out into countWithoutPlayTime and that FilterCommand now uses it too, so both commands count the same way.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/29#discussion_r4351444285" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

parsePick reads the same as parseFilter (line 134), apart from the command it builds. Would a shared helper that parses "COUNT [/time MINUTES]" be worth it, so a future change to that format only needs to happen once?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/29#discussion_r4351471484" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Filter says the untimed games "were left out", but pick says they "were not considered". Was the different wording on purpose? NO_TIME_LIMIT and describeCriteria also repeat what FilterCommand has. Could the two commands share them, so the messages can't drift apart later?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/32#discussion_r4351716607" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Until now every field in Game was final, so a game never changed after it was made. edit builds a new Game and swaps it in. With addTag/removeTag, tag changes the game in place instead. Was mixing the two approaches on purpose? Something like a withTag method that returns a new Game would keep tag working the same way as edit.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/32#discussion_r4351721718" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that the tag rules live in one class, and that the regex guarantees a tag can never contain “|” or “,” and break the data file. Having the parser and the decoder check tags the same way is a nice touch.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/32#discussion_r4351727313" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This is now the third command, after edit (and untag at UntagCommand.java:39), that repeats the index check and borrows DeleteCommand’s message. Would a shared helper that returns the game for a list number, or throws, be worth adding? Then delete, edit, tag and untag would all check the index in one place.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/33#discussion_r4351747538" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

“filter 4 /time 45” and “pick 4 /time 45” both tell the user when games were left out for having no play time, but “filter 4 /time 45 /tag party” doesn’t. When I tried it, Codenames (tagged party, no play time) disappeared without any note. Could this show the same note as filter and pick?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/33#discussion_r4351752215" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Now that this class handles COUNT and /time as well as /tag, it can do everything FilterCommand does, plus a tag. Would it be simpler to give FilterCommand an optional tag instead? Then filter would have one class, and the criteria text, the “left out” note and the 0-means-not-given constant (line 22) wouldn’t be duplicated.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/33#discussion_r4351761902" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

UntagCommand borrows TagCommand.quote here. Could quote live somewhere shared, so the two commands don’t depend on each other? Also a tiny one: Parser.java:335 still uses “untag 2 party” as its example, while tag’s example was updated to show several tags.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/65#discussion_r4442976235" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

When /diff is used with /tag, games with no difficulty recorded are left out without any note. filter /diff easy /tag party doesn’t mention a party game with no level, but filter 4 /diff easy does (“1 game(s) for 4 players were left out because they have no difficulty recorded”). Could the /tag form add the same note, so both forms of filter behave the same way?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/65#discussion_r4442980421" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The level is shown as a bare word, e.g. Catan (3-4 players, 60 min, medium). Since Difficulty#describe() already exists, would medium difficulty be clearer? It can’t be mistaken for a tag or a play-time note that way.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/65#discussion_r4442988187" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This bullet says only COUNT and /time MINUTES are optional, but the format line above now includes [/diff LEVEL]. Suggest adding /diff LEVEL to this bullet.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#discussion_r4449995458" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

A few features have no user story yet:
- filter /notplayedin DAYS: host who wants variety, hide games played recently, so the group does not repeat the same game
- lentout: host who lends games, see all games that are lent out, so they know who to chase
- tags: host with many tags, see all the tags in use, so they can filter by one without guessing
- unrate: host who rated by mistake, undo a rating, so pick stays accurate
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#discussion_r4450001767" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The example list ("play sessions, ratings and difficulty") leaves out lent, from, due and unavailable, which are also named fields. Maybe "such as play sessions, ratings, difficulty and who has the game"?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#discussion_r4450009178" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

These commands have no test case yet: help, find, sort, tag/untag, tags, lentout and filter /notplayedin. Could you add a step for each?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#discussion_r4450015775" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Since pick is random, a tester might not see Azul come up more often in just a few tries. Maybe "Over many tries, Azul (rated +3/-0) is likely to come up more often than the others"?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#discussion_r4450017367" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could this mention that games keep their list numbers? With the sample data, Hive (3) is skipped, so the list goes 1, 2, 4, 5.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/75#discussion_r4450672385" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice cleanup: one method instead of two near-copies, and the minimum makes the different rules for ratings and player counts visible right where each number is read. The comment on why a count may be 0 helps too.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/75#discussion_r4450678941" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we add a test that a rating count of exactly 0 still loads, e.g. decodeLine("Catan | 3 | 4 |  |  | ratings=3/0") keeps +3/-0? That 0 is the reason parseNumber takes a minimum. Right now only the -1 case is tested, so a later change to minimum 1 would still pass every test.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#issuecomment-6593363382" expanded>
<div slot="header">

**20 :octicon-comment:** %%(other comment)%%
</div>

Team checklist before the 14:00 deadline today, from checking the current master (57ed538):

Must do
1. v2.1 release: the latest release is still v2.0 (29 Oct). Once the last PRs are merged, someone needs to tag v2.1 on master, attach [T11-4][GameVault].jar, and submit the JAR plus the UG and DG PDFs on Canvas. Who is taking this?
2. Merge this PR: until it is merged, master still has template placeholders for the DG target user profile, value proposition, NFRs and manual testing, and the website home page.
3. DG Acknowledgements (line 5) is still "``{``list here sources of all reused/adapted ideas...``}``", even after this PR. Suggested: the SE-EDU AddressBook-Level3 DG structure, JUnit 5, the Shadow Gradle plugin and PlantUML.

Should do if there is time
4. The root README.md is still the template ("This is a project template for a greenfield Java project. It's named after the Java mascot Duke...").
5. The DG has no architecture or design overview. "Design & implementation" starts straight at "Edit feature", with no diagram or summary of the main components (Parser, Command, Game/GameList, Storage).
6. The DG Edit feature section (line 10) says edit changes "a game's title and/or player range", but edit now also handles time, difficulty and tags.
7. No CI checks ran on this PR. Can someone confirm the Java CI workflow still triggers on PRs before the final merges?
8. docs/team/johndoe.md is a leftover template file. It is not linked from About Us, so it is harmless, but it could be deleted.

Also, remember everyone needs to submit their own PPP PDF on Canvas ([T11-4][Your Name]PPP.pdf). The overview plus summary has a 2-page limit.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 14. MAIG..ILLE `@camimaigrot` (**19** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/19#discussion_r4176531640" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Not sure "Command has incorrect syntax" is super efficient. Maybe "Syntax error"/"Command syntax error" is enough (the format seems better if you look at the issue parameter description of ClubFlowException)
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4345900453" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4345923462" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice to use assertions 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4345929878" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice, better written
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4345958163" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Constructor is hard to read, can refactor
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4346100905" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Very clean 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/47#discussion_r4357292508" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Can say "creates a addPhoto command" for clarity
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/47#discussion_r4357338651" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Might wanna do this using clubflow exceptions instead of print
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/47#discussion_r4357362608" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I think no need for //@@author twice in the file
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/47#discussion_r4357364353" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

//@@author can be removed here
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/47#discussion_r4357389206" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Since it was written //REMOVE!! not sure if we should keep that one
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/50#discussion_r4370469240" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I'm not sure I understand the printSyntax flag
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/50#discussion_r4370472784" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Having editEvent as "e" only might be confusing (thinking about edit and then wondering what we're editing)?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/50#discussion_r4370474278" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Actually since it's the only thing we can edit for now, it might be okay
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/62#discussion_r4395694809" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

That's a great addition!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/62#discussion_r4395723374" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Great corrections here, thanks 💯 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/80#discussion_r4442459841" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

V useful additions 👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/80#discussion_r4442464488" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

👍 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/80#discussion_r4442498528" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Oh great addition
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/29#issuecomment-6148938621" expanded>
<div slot="header">

**20 :octicon-comment:** %%(other comment)%%
</div>

Should do logging to a file instead, since it disrupts terminal flow
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 15. CAO ..YUAN `@littlecrawler` (**19** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/14#discussion_r4226773936" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good tests for following the naming convention.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/11#discussion_r4226818522" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that WhatsCookingException is caught inside the loop. An unrecognised command can display an error while allowing the user to enter another command.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/11#discussion_r4226824641" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we also add tests for the exit alias and blank input? This would document the expected behaviour for these inputs alongside the existing bye and unknown-command tests.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/12#discussion_r4226837489" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that the recipe is added to RecipeList only after the ingredient and step checks finish. This prevents a partially constructed recipe from being saved when either check fails
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/12#discussion_r4226841722" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that this test covers both an empty ingredient between commas and a trailing comma. The trailing-comma case is especially useful because String.split normally drops trailing empty strings.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/14#discussion_r4226851534" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we catch NumberFormatException here and convert it to WhatsCookingException? For example, retrieve 2147483648 passes the digit check but exceeds the int range, so the exception would escape the main loop's handler. A regression test would help cover this case.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/14#discussion_r4226855430" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we use a recording Ui to assert which recipe is displayed? This test currently checks that execution completes without an exception, but it would also pass if no recipe were displayed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/16#discussion_r4226864401" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that this test checks the exact matching indices and their order. Having a non-matching recipe between the two matches helps catch mistakes that checking only the result count would miss.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/16#discussion_r4226868283" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I noticed that search is case-sensitive, while retrieval by title is case-insensitive. Is this difference intentional? For example, searching for chicken will not match Chicken Pasta. Could we agree on the intended behaviour and document it?

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/24#discussion_r4260855294" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice implementation! One small edge case: negative numbers like -1 are currently treated as recipe names rather than invalid indices. Might be worth handling this more explicitly in the future.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/24#discussion_r4260860394" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good test coverage for both index-based and name-based deletion!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/26#discussion_r4261657294" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Maybe we should keep the original negative index check, since assertions are disabled by default and removing the check could change the exception behavior.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/26#discussion_r4261662775" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Minor nit: Could we remove this TODO since the retrieve functionality has already been implemented?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/41#discussion_r4356811269" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Minor suggestion: Could we return an unmodifiable list here to prevent external code from accidentally modifying the stock directly?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/41#discussion_r4356821571" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should we validate that no extra arguments are provided for the `list` action? Currently, `stock list something` would still be accepted.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/41#discussion_r4356842230" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we extract the repeated name and unit matching logic into a helper method? This would reduce duplication between `add()` and `remove()`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/48#discussion_r4390265577" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Removing 5 eggs when only 3 exist deletes the stock before throwing an exception. Please check the total quantity before modifying any items, and test that failed removals leave the stock unchanged.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/48#discussion_r4390279801" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Adding 0.1 kg and 0.2 kg of flour with different expiry dates, then removing 0.3 kg, leaves a tiny residual batch. Please handle near-zero remainders or use exact arithmetic, and test that the stock becomes empty.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/48#discussion_r4390315672" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Dated batches are removed before undated ones. This example should remove 2 dated eggs and 2 undated eggs, leaving 1 egg without an expiry date. Please update both expected results.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/65#issuecomment-6593450249" expanded>
<div slot="header">

**20 :octicon-comment:** %%(other comment)%%
</div>

I closed and reopened this PR to try to retrigger the CI workflow.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/67#issuecomment-6594467436" expanded>
<div slot="header">

**21 :octicon-comment:** %%(other comment)%%
</div>

 closed and reopened this PR to try to retrigger the CI workflow.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 16. KATA..EDDY `@Rohita-29` (**18** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/36#discussion_r4281244833" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we remove the placeholder "Error message." prefix and use a clearer user-facing message like "Command not recognised. Please try again."?

Also could you add a regression test for the above

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/39#discussion_r4281410747" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

loans are associated with equipment using the item ID. What happens if equipment is deleted and its ID is reused while an active loan for the original equipment still exists?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/39#discussion_r4281491469" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Just checking one case. In a normal command such as add i/USB Camera id/001 type/camera cond/1, id/ marks the beginning of the equipment ID.

However, if the equipment name itself contains id/, such as add i/USB id/card reader id/001 type/accessory cond/1, the program may mistake the id/ inside the name for the actual ID field and reject the command.

Is this intended? If names should be allowed to contain text like this, could we add a test for this case? Otherwise, we could document this restriction.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/39#discussion_r4281536068" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Can we use “Item ID” instead of “Equipment ID” so that the terminology matches the command format and the other ID validation messages?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/118#discussion_r4388460481" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

`clearBundles()` clears only the in-memory list, but bundles are persisted in `data/bundles.txt`. After a successful restore, restarting without another successful bundle save can reload the old bundles; if one references equipment absent from the restored snapshot, startup fails. Please persist the cleared bundle state as part of the restore transaction (including rollback on failure), and add a restart test using a persisted bundle that references equipment not present in the backup.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/118#discussion_r4388476211" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

`restore` cannot run when startup data fails to load because `startupError` handles the command first. Please allow restoring from a valid backup after a startup load failure and add a test for it.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/118#discussion_r4388480806" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Please add a test that forces a failure after file replacement starts and verifies that all original files and in-memory data are restored.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/137#discussion_r4388627136" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Equipment names can contain `|`, but this character is also used as the table’s column separator. For example, `Camera | Kit` would look like an extra column and make the row unclear. Please display `|` safely inside table values and add a test covering this case.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/137#discussion_r4388635306" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The `case` labels and their bodies should be indented inside the `switch` block to follow the course Java coding standard. Please apply the same indentation to every case in this switch.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/140#discussion_r4394001920" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

`help unknown` hard-codes `[ERROR]`, so it bypasses `ConsoleOutput` and will not use red colouring as promised in the User Guide. Could this use the shared error output, or should the guide clarify the exception?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#discussion_r4442718106" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

parse fields is not an EquipmentFilter self-call; the implementation calls EquipmentFields.parse(...). Please show that lifeline or represent this as a note.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#discussion_r4442721394" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

EqmManager always calls viewEquipment(matches) once; it does not branch for empty results. Please correct the flow and regenerate the SVG.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#discussion_r4442760759" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

FileSnapshot.capture(file) belongs to LoanStorage.FileSnapshot, not LoanReturnStorage, and construction occurs inside capture. Also, wrap as LoanReturnUnsuccessful is a statement rather than a method call. Please correct these and regenerate the SVG.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#discussion_r4442765518" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The failure fragment starts after live-file replacement has completed, so it cannot represent a replacement failure. Please restructure it so replacement, bundle-clearing and reload failures all lead to rollback.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#discussion_r4442814449" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The object diagram is added by PR #168 rather than PR #166. Please cite #168 for this contribution or separate the evidence.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#discussion_r4443337515" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Validation still shares the rollback extension with save failure. Validation occurs before any files are captured or written. Please separate them: validation failure leaves state unchanged, while only save failure attempts restoration.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#discussion_r4443344159" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Partially fixed in commit 1953b5c, but the failure branch still shows only Live --> Backup: failure. Bundle-clearing and handler-reload failures are not represented. Please route failure from any transaction step into the common rollback flow.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/180#discussion_r4446454828" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[P2] Preserve teammate contributions in full-file author blocks

This file-wide `@@author rktheg` block also attributes complete tests added by Yi An, including `parse_lowercaseId_selectsCanonicalEquipment` and `parse_idAfterNameField_keepsBothFields`, as well as later assertions contributed by holsoma. Please restrict the marker to Kaushal-authored regions and check the other newly tagged whole test files for the same issue.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/15#discussion_r4240641178" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

made changes but if the same item was loaned twice on the same date, it still refuses
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#discussion_r4370628770" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added the `list overdue` command to the User Guide and command summary. I also documented the displayed fields, the handling of returned and due-today loans, the no-results message, and that the command is read-only.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#discussion_r4370628906" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

fixed it 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#discussion_r4370629954" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Moved the INFO log before the empty-results check. The valid zero-result case is now logged as Viewing 0 overdue loan(s) before the method returns.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#discussion_r4370631452" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added a regression test for a loan due at 23:59 on the reference date. The test confirms that overdue detection is date-based and the loan is not considered overdue until the following day.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#discussion_r4370632703" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#discussion_r4370634104" expanded>
<div slot="header">

**25 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added the @throws NullPointerException entry to the Javadoc because the method explicitly rejects a null reference date.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/100#discussion_r4370998771" expanded>
<div slot="header">

**26 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

fixed in 8eb9c3d. I updated the User Guide to clarify that compatibility comparison is currently an internal API for follow-up features and that there is no CLI command displaying the result. I also clarified the UNKNOWN and INCOMPATIBLE precedence rules.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/100#discussion_r4370999722" expanded>
<div slot="header">

**27 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in 8eb9c3d. Camera.getDetails() now uses the shared EquipmentDetailFormatter for the mount, thread and battery fields, keeping formatting and persistence consistent with the other subclasses.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/100#discussion_r4371001910" expanded>
<div slot="header">

**28 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in 8eb9c3d. I added a persistence-to-reload-to-comparison test for compatible and incompatible equipment. The tests also verify that a known mismatch takes precedence over an unknown value, while compatible plus unknown returns UNKNOWN.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/101#discussion_r4378635794" expanded>
<div slot="header">

**29 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed in `76bf0dc`. I added an integration test covering issue → return with updated damage/remarks → condition update → re-loan → restart. It verifies that the original returned loan retains its original snapshot while the new loan records the updated condition, damage, and remarks after reload. The focused test and full `clean check` pass.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/101#discussion_r4378639992" expanded>
<div slot="header">

**30 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed in `76bf0dc`. The successful legacy-loan path now emits an INFO log stating that the issue-time condition was not recorded. I also added a regression test that verifies the log level, message, and loan ID. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/101#discussion_r4378644220" expanded>
<div slot="header">

**31 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Addressed in 76bf0dc. findLoanForViewing now asserts that numLoans matches loans.size() before iteration and that every loan entry is non-null before access, consistent with the other loan-query methods.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/172#discussion_r4442524833" expanded>
<div slot="header">

**32 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in commit 06938c5. The text now says only the temporary collection and display utility are omitted.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/172#discussion_r4442527529" expanded>
<div slot="header">

**33 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in commit 06938c5. Removed the statement-only self-call and changed the date read and list addition to notes.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/187#discussion_r4446164790" expanded>
<div slot="header">

**34 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in `70c7066`. The test now creates a genuine canonical record through `EquipmentHandler`, saves its exact contents before loading, and verifies that loading leaves the file byte-for-byte unchanged.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/187#discussion_r4446169330" expanded>
<div slot="header">

**35 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in `70c7066`. The `Rohita-29` test block now closes with `// @@author`; it no longer opens a `MatthewLeon888` block over the existing tests.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/30#issuecomment-6188704274" expanded>
<div slot="header">

**36 :octicon-comment:** %%(other comment)%%
</div>

Could you please update this branch with the latest `upstream/master` and rerun the checks? It is currently four commits behind, and `master` has newer changes in `build.gradle` and `EquipmentHandlerTest.java`.

Alternatively, please enable **Allow edits from maintainers**  on this PR so I can update the branch. Thanks!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/96#issuecomment-6397764916" expanded>
<div slot="header">

**37 :octicon-comment:** %%(other comment)%%
</div>

Thanks for the review. I’ve addressed all the feedback and rebased the branch onto the latest master.

The updates include:

documenting list overdue in the User Guide and command summary;

adding it to the in-app help output and its tests;

updating the Developer Guide to describe the feature as implemented;

logging the zero-result case;

covering loans due later on the reference date;

adding the requested invariant assertion and API documentation; and

using the application’s configured Clock for consistent date handling.

All review conversations have been resolved, ./gradlew clean check passes, and GitHub CI is green.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/100#issuecomment-6398246740" expanded>
<div slot="header">

**38 :octicon-comment:** %%(other comment)%%
</div>

All requested changes have been addressed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#issuecomment-6572217488" expanded>
<div slot="header">

**39 :octicon-comment:** %%(other comment)%%
</div>

PR #172 now covers issue #84 with both the overdue-loan class and sequence diagrams. This PR currently adds an overlapping `OverdueLoanSequence` source, SVG and DG section, which will cause duplication and merge conflicts.

Could you remove the overdue-loan diagram changes from this PR while retaining the other DG improvements? We can then merge #172 first and rebase this PR onto the updated `master`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#issuecomment-6578104714" expanded>
<div slot="header">

**40 :octicon-comment:** %%(other comment)%%
</div>

PR #172 is now merged, and this branch is seven commits behind master. Please merge the latest master into this branch, renumber the overdue diagrams as Figures 17 and 18 after Figure 16, and rerun the documentation and build checks.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/168#issuecomment-6579704332" expanded>
<div slot="header">

**41 :octicon-comment:** %%(other comment)%%
</div>

LGTM. Thanks!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-1/tp/pull/180#issuecomment-6585968541" expanded>
<div slot="header">

**42 :octicon-comment:** %%(other comment)%%
</div>

[P3] Restore method-separating blank lines

Removing the broad author markers also removed existing blank lines between adjacent methods in `EqmManager`, `Equipment`, `EquipmentHandler` and `LoanStorage`. Please restore those blank lines so the attribution cleanup does not introduce unrelated formatting changes or reduce method-level readability.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 17. IAN ..IAYI `@naieel04` (**16** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/11#discussion_r4203266440" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Shall we change all 'double' variables to BigDecimal? 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/16#discussion_r4243208133" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should this file be left out from the team repo?

As this controls local editor UI prompts, its not relevant to the project and users may have their own preferred settings
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/35#discussion_r4260591341" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Currently `oldAmount` and `amount` are raw BigDecimal type. This results in a formatting inconsistency in the Log Message. Example: if `amount=1200.5 `,  it will output `1200.5 `rather than `1200.50`

Shall we use the `formatMoney()` method ?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/45#discussion_r4355166945" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Easy to read and I like the use of examples.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/71#discussion_r4410020156" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Minor Bug whereby the case-insensitive search misses some unicode text.

When lowercasing, it may change characters differently depending on language, so equivalent uppercase and lowercase text may fail to match.

Example: Turkish capital letter 'i':  `İ` lowercases to two Unicode characters:  i"İstanbul" → "i\u0307stanbul"
So `"İstanbul".toLowerCase(Locale.ROOT).contains("istanbul")`  may return `false` .
Certain symbols such as _greeks_ (Σ, σ, ς) may also cause bugs.

Can consider using `String.regionMatches(true, ...)` instead to avoid this unicode pitfall.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/71#discussion_r4410029903" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Clear and readable user guide . Nice!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/87#discussion_r4419882052" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

in the preview, there is a leftover bullet point here.

could you remove it at a later time for neatness.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/87#discussion_r4419893948" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that you included links to PR for quick reference

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/90#discussion_r4421004664" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Missing content for your contributions to team's PRs.

Could you add some examples here?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/90#discussion_r4421008250" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Missing content for review of peers DGs.

Could you add link to your comments on other group's PR?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/112#discussion_r4443000541" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should we specify the currency of `MAX_AMOUNT ` is SGD? 

Users who utilise currencies in high denominations may be confused by this
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/115#discussion_r4443256088" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Note that Cash-flow chart can miss a newly due allowance

Could we add any due allowance before running the cash-flow chart,  just like how the `history` command works in `FinNUS.java`?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/115#discussion_r4443316826" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Chart Syntax defined here repeats the definition in `Parser.java`. Other parser errors generally reuse `CommandWord` metadata, and would keep help text and error messages stay consistent.

Could we reuse the chart syntax stored in `CommandWord` here?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/115#discussion_r4443320720" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Chart Syntax defined here repeats the definition in `CommandWord.java`. Other parser errors generally reuse `CommandWord` metadata, and would keep help text and error messages stay consistent.

Could we reuse the chart syntax stored in `CommandWord` here?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/141#discussion_r4451061766" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Delete diagram shows a return on the invalid-index path that the code does not take.

The invalid-index branch shows Delete --> FinNUS: FinNusException. The command actually throws FinNusException, which the application catches before showing the error. 

Should we depict it as an exception being thrown and caught, rather than a normal return?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/141#discussion_r4451071813" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

 should contain : `throw FinNusException` to indicate it throws an exception not a normal return
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/121#discussion_r4445885589" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

okay will do!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/121#discussion_r4445886586" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

I'm okay to leave it as your author tag since it was mainly written by you
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/121#discussion_r4445900651" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

okay will add to PR body description
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/121#discussion_r4446345596" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Okay will change
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/issues/10#issuecomment-5998463781" expanded>
<div slot="header">

**21 :octicon-comment:** %%(other comment)%%
</div>

AS a first time user, I want see a list of  commands available to me so I don't have to memorize syntax to get started
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 18. WEN ..G-JU `@lulu-wen` (**15** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/44#discussion_r4271993977" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should this be case-insensitive (e.g. `Exit`), or is exact lowercase intentional to match how every other command in this app is matched?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/45#discussion_r4271994486" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I notice this is a `RuntimeException` used purely for control flow rather than an actual error condition — did you consider having `readEquipment` return `null` for both EOF and explicit cancel (perhaps distinguished by a second signal), instead of introducing an exception type just for this?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/45#discussion_r4271994504" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that this loops over all four prompt positions in one test instead of four separate test methods.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/46#discussion_r4271995099" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that this matches `BorrowerCli`'s exact prompt string — the two consoles finally look like the same product.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/48#discussion_r4271995546" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should this wrapping live in `LabLog`/`BorrowerCli` where the text is printed, instead of inside `HelpCommands` itself? Right now every caller of `execute()` gets the separators whether or not they want them — e.g. when the return value is reused in #46's startup banner.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/49#discussion_r4271996039" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This check also exists in `LabLog.run()` right before `readEquipment()` is called — was keeping both intentional as defense-in-depth for future callers of `addEquipment` directly, or could `LabLog` just catch the exception from here instead of pre-checking?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/49#discussion_r4271996054" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that this test drives the full console flow (invalid field, then duplicate, then success) in one scenario instead of three separate unit tests — it reads like an actual user session.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/50#discussion_r4271996615" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that availability is derived the same way #13's warning does it, instead of adding a new status field — keeps a single source of truth for what "on loan" means.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/51#discussion_r4271997244" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should this comparator live on `LoanBook` as a reusable method, since `BorrowerCommands.listLoans()` sorts active loans the same way? Just asking — not blocking this PR on it.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/52#discussion_r4271997676" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

`loan` and `add-borrower` both accept their prefixed fields in any order — was requiring `d/` before `desc/` here a deliberate simplification, or worth matching the other commands' pattern for consistency?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/53#discussion_r4271998139" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The one-line `add ASSET_ID n/.. c/.. m/.. l/..` form rejects a duplicate asset ID via `EquipmentAddCommands`, but this wizard-mode branch (`add ASSET_ID` then four prompts) calls `inventory.addEquipment(equipment)` directly with no duplicate check and no try/catch around it. In isolation that's fine since nothing in this PR makes `addEquipment` throw — but once #49 lands (which makes `Inventory.addEquipment` throw `IllegalArgumentException` on a duplicate), typing `add OSC-001` for an asset ID that already exists would throw straight out of `run()` uncaught. Might be worth adding the same pre-check to this branch now, so the two PRs don't need to be reconciled by hand later.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/54#discussion_r4271998656" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that the equipment-name lookup is wired to the real `Inventory` here instead of `BorrowerCli`'s `assetId -&gt; null` — that closes the "Unknown equipment" gap too.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/54#discussion_r4271998665" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Thanks for updating this Javadoc along with the behavior — I'd left a note here in #12 saying borrower checking "belongs with #10 and #11," so it's good to see that followed through rather than left stale.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/55#discussion_r4271999230" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should duplicate-asset-ID rejection apply to in-memory sessions too, or is gating it on `store != null` intentional? As written, `new LabLog()` (used by a lot of other tests) can still register two units with the same ID, while a persistent session can't.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/55#discussion_r4271999244" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that this rejects loading a file with two simultaneously active loans for the same unit — keeps the "at most one active loan per asset" invariant intact even across a restart.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/44#issuecomment-6170411559" expanded>
<div slot="header">

**16 :octicon-comment:** %%(other comment)%%
</div>

LGTM. I like that this mirrors the main console's exit naming so both consoles feel consistent, and BorrowerExitTest covers the exact edge case I'd worry about: exit extra not matching so it falls through to the normal error path instead of silently exiting.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/46#issuecomment-6170471257" expanded>
<div slot="header">

**17 :octicon-comment:** %%(other comment)%%
</div>

LGTM. This is exactly what #30 asked for, and printing the command summary once via help.execute("help") instead of duplicating the text is a nice touch.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/105#issuecomment-6342674270" expanded>
<div slot="header">

**18 :octicon-comment:** %%(other comment)%%
</div>

Nice implementation! I like how availability is derived from the shared `LoanBook`, keeping it consistent with `list` without maintaining a separate status field.

The read-only lookup and clear error handling make the command straightforward to use. It's also good to see the help text, UG, and DG updated alongside the feature.

I ran `gradlew.bat check` with Java 25, and all 91 tests and both Checkstyle tasks passed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/100#issuecomment-6345390868" expanded>
<div slot="header">

**19 :octicon-comment:** %%(other comment)%%
</div>

Nice! I like that sorting uses a copied inventory snapshot, keeping the original registration order unchanged. The asset-ID tie-breakers also make the results predictable when values match.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 19. ONG ..SAAC `@ong04` (**14** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/110#discussion_r4431387793" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice split of pay into parse → validate → apply → confirm. Every check still runs before applyPayment changes anything, so a rejected payment still leaves all lessons untouched.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/110#discussion_r4431395027" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Is "an optional date" accurate? Every score is saved with a date: if d/ is left out, today's date is used. Would "a date (today if not given)" be clearer?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/110#discussion_r4431401966" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

pay now throws IllegalArgumentException and lets execute() add the "Error: " prefix, but mark (further down) still returns "Error: ..." strings directly. Should mark be changed to throw as well, so the payment commands handle errors the same way?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/112#discussion_r4431489620" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should this constructor call also have a dotted return (e.g. `Lesson --> Data : lesson`) and an activation bar on lesson:Lesson? The other diagrams draw a return after new Score(...), new Homework(...) and FollowUpTask(...), so this one looks inconsistent.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/113#discussion_r4432232137" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The filter-cancelled-lessons branch doesn’t have a PR on the team repo yet, so the evaluator has no link to check. Are you planning to open one before the PPP deadline? If it doesn’t get merged in time, is it better to leave this out, since the PPP is meant to show work that’s in the product?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/113#discussion_r4432233238" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Same question here: is there a PR for these DG sections and the five diagrams? The current DG already mentions CommandAliases and LessonFilterCommand in the architecture table, but there’s no section for them yet. A PR link would let the evaluator see the diagrams.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/113#discussion_r4432234090" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Just a reminder that this TODO is still here. It’s hidden on the website, but will you remember to clear it after the remaining PRs are merged?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/113#discussion_r4432236021" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Does this link work?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/116#discussion_r4436131729" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could this use the existing money(amount) helper at the bottom of this class instead of "$" + amount.setScale(2, RoundingMode.HALF_UP).toPlainString()? Then every amount in this class is formatted the same way.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/116#discussion_r4436133492" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This repeats the “owed” rules from PaymentCommands (not paid, not cancelled, dated today or earlier). If someone later changes how owed works, could the two drift apart? A shared helper, such as Lesson.isOwed(today), would keep them in sync. This could be a follow-up rather than part of this PR.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/116#discussion_r4436135247" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should a lesson the student was absent from count as their “last lesson”? Right now an absent lesson counts, so a student who missed their lesson last week looks as if they were seen recently. Is that intended for “who needs attention first”?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/116#discussion_r4436137003" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Would it be worth adding a boundary test for a lesson dated exactly today? It should count for both sorts. The tests cover past and future lessons, but not the boundary between them.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/126#discussion_r4440972456" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The new test covers a failed read at startup. Would it be worth also testing a failed reload, and that a successful reload or save turns automatic saving back on? Those are the other places this flag changes.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/126#discussion_r4440976414" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could the 5 be " s/o ".length(), or a named constant? It’s not obvious at first that 5 is the length of the separator.

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/115#issuecomment-6559712403" expanded>
<div slot="header">

**15 :octicon-comment:** %%(other comment)%%
</div>

> I’d suggest making the `flagged` list ordering deterministic instead of relying on the underlying iteration order of `data.getStudents()`. Right now the active/archived split is enforced, but within each bucket the results are still ordered by storage order, which can vary after a reload or a file edit. For a command that is meant to present a stable, user-facing list, it would be safer to sort by student ID (or name) inside the `flagged` output so the order is predictable and reproducible across sessions.

Thanks, good catch! Fixed: flagged now uses findStudents, which sorts by numeric ID. I didn’t use thenComparing(Student::getStudentId) directly because it compares IDs as text, so S10 would come before S2. Added a test with an out-of-order data file that covers both.

About the merge conflict with [AY2627S1-CS2113-W12-2/tp#116](https://github.com/AY2627S1-CS2113-W12-2/tp/pull/116): it’s in StudentCommands.list, on the line that prints each row. Keep both changes: the .append(student.isFlagged() ? " [flagged]" : "") from this PR, followed by the if (SORT_OWED...) / else if (SORT_LAST...) block from [AY2627S1-CS2113-W12-2/tp#116](https://github.com/AY2627S1-CS2113-W12-2/tp/pull/116). I’ve tested this combination locally and all tests pass.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 20. NGUY..KIET `@YoosnK` (**14** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/16#discussion_r4215613297" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

should reword this to "if the name includes spaces"
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/16#discussion_r4215752136" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

this has potential to be more generalized for commands that can run in current inventory or specify an inventory
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4220492186" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

rename to reduce
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4220576213" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

rename this to reduceCount
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4220637887" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

add a `src` and `dest` field (String) to the Order, in the Import `dest` is set to the current inv, in Export the `src` is set to current inv.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4220718803" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

you can use splitNameAndOptions here instead
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4220819145" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

can use requirePositiveDecimal here
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4222621277" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

should also have getters for src and dst since Orders are meant to be read
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/24#discussion_r4254946496" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Processor shouldn't handle loading and saving, Storage does that
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/30#discussion_r4291505842" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

i think you can specify this as "developer bug" to make it more distinct from regular bugs
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/30#discussion_r4291642308" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

i think it's more like only subcommands with non-null `rest` uses `splitNameAndOptions`?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/86#discussion_r4444767414" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

this should be InputReader, Printer
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/86#discussion_r4444782850" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

missing activation bars
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/86#discussion_r4444797957" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I think we can just leave the old one as it is, since the last time the TA mentioned that this is only missing 2 activation bars in the `c:Command` part, we only need to fix that.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/27#discussion_r4255994208" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

we can, but instead of numbering, we can name them by time, e.g. `inventories.json.2026-10-13T14-03-22.bak`
Also backup only happens when something go wrong, so it's unlikely that they will pile up.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/36#discussion_r4356879514" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

I moved and renamed them for clarity
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/75#discussion_r4442733566" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Both files are now saved at startup whenever any name changes in either file, including exact duplicates
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 21. LIM .. SIN `@wunicorn21` (**13** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/18#discussion_r4260049946" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

might print a stray comma depending on the fields inputted. Maybe can adjust for the different types of inputs
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/18#discussion_r4260062878" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

anything typed after view is ignored so maybe can mention in UG or something
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/18#discussion_r4260074981" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

might want to add check for valid recipe number checks
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/36#discussion_r4351992204" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

in line with the input
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/36#discussion_r4351996249" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

good update
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/39#discussion_r4355937178" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

the dotted lines contain the descipriton>

multiplicity?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/39#discussion_r4355941560" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

makes use of the serving size variable from addCommand
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/39#discussion_r4355949546" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

removed magic numbers (nice)
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/50#discussion_r4390456835" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

duplicated number with previous merge/update
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/50#discussion_r4390507723" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

include itnernal brackets?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/50#discussion_r4390518347" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

DG and UG examples not completely matching
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/56#discussion_r4412514970" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

will add diagram on my end
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/72#discussion_r4451125546" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

WhatsCooking is a command-line recipe manager for home cooks who prefer typing. Users store recipes with their
ingredients, steps and notes, find them quickly, resize them for a different number of servings, check possible
allergens and keep track of the ingredients they have at home.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/issues/19#issuecomment-6170504739" expanded>
<div slot="header">

**14 :octicon-comment:** %%(other comment)%%
</div>

   Done in #21 
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 22. CHAN.. RAY `@czfray` (**13** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4336476883" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Damn comments on private fields as well, awesome
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4336492509" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

very comprehensive tests! 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4336509377" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Yo thats a lot of tests, very nice 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4336530089" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Two spaces are left every line here in the print function. Maybe create a function in ui OR change ui.print that allow automatic indentation?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4336557733" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

why throw illegal argument exception and not an argument inheriting clubflowexception? 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4336561915" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

good syntax guide!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/57#discussion_r4384433307" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

maybe user logger to log it instead of just letting it catch silently 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/58#discussion_r4389640264" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

why only this line add the letter E, but the other dont add the ABCs?
like shldnt appendix requirements become Appendix: Requirements D or something?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/58#discussion_r4389643064" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

very nicely written
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/70#discussion_r4436151426" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

code is a bit nested, maybe a switch statement here works better?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/77#discussion_r4439492100" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

nice
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/77#discussion_r4439499954" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

very comprehensive testing!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/77#discussion_r4439507499" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

maybe adding some indentations would look nicer visually for a list (using eugene's ui.print indentation feature), but this is optional!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/50#discussion_r4370595745" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

oh that was a typo it shld be ee😭😭
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 23. SEOW..G SI `@seowcs` (**12** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/71#discussion_r4295011800" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

good use of constants for easily adjustable difficulty settings

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/71#discussion_r4295028222" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

good use of exception to handle a non standard operator
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/71#discussion_r4295033920" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

random can be a more suitable name, eg randomSeed
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/95#discussion_r4333171556" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

great use of macros in private static final!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/95#discussion_r4333175015" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

great compartmentalisation with using the cmmand handler class
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/118#discussion_r4390473184" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

better to pass in a random object as a parameter than to create a new one
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/118#discussion_r4390484052" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

good use of method overriding for polymorphism
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/118#discussion_r4390487802" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

abstraction makes code simpler
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/120#discussion_r4390661077" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

clear link between classes in the class diagram
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/120#discussion_r4390666846" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

better to show multiplicity
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/150#discussion_r4425778576" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

much clearer with the new alt block to show seperate control flow logic

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/150#discussion_r4425792204" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

addition of the multiplicity and directed assocations communicate the idea of the class diagram much more clearly
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/24#discussion_r4185127654" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

resolved
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/122#discussion_r4390786111" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

will implement for future iteration
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 24. KANG..YANG `@KKYTester` (**11** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/21#discussion_r4226526488" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I think can rename to ORDER_ID to align with ITEM_ID
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/21#discussion_r4226653335" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

done
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/27#discussion_r4255888628" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should we consider creating a new inventories.json.bak.1, inventories.json.bak.2, inventories.json.bak.3 ... etc. instead of completely replacing the older backup?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/27#discussion_r4256032416" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Okay that sounds good to me. Just might have to take care of potential edge case where someone needs two backups in the same second
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/53#discussion_r4408223111" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I think these PRs you reviewed for me could be added here:

Helped clarify documentation choices:
https://github.com/AY2627S1-CS2113-W14-4/tp/pull/34
Meaningful advise on defensive code added:
https://github.com/AY2627S1-CS2113-W14-4/tp/pull/31

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/60#discussion_r4411760541" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Bug: Lets say you have two inventories, A and B. If you create a transfer from A to B, then run `inv rename A B`, the cancelled transfer becomes B -&gt; B which OrderStorage rejects, as a result there is a save failure.

Allowing such a rename becomes quite confusing as well because transferring B -&gt; B is not particularly useful information.

I suggest rejecting renames that will cause such save failures. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/60#discussion_r4411863325" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

bug: `inv rename Shop " New Shop "` stores the surrounding spaces as part of the name. Thereafter ` New Shop ` with leading and trailing spaces cannot be entered or deleted at all because we cannot enter the leading and trailing spaces.

Take note that `inv add " Another Shop "` will save the name as `" Another Shop "` together with the "".

I suggest aligning with this otherwise people have to manually edit the save file to delete their renaming mistake
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/65#discussion_r4411931475" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I think it might be a good idea to remove the "pending review" because you will certainly merge PR 60 by tonight. Can make things more convenient for yourself to not have to create a new PR just to remove "pending review"
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/65#discussion_r4411969199" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Can you help me change `team/johndoe.md` to `team/kkytester.md`? Much appreciated!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/60#discussion_r4413388223" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Add INV_RENAME here too to keep the DG aligned with the code
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/91#discussion_r4450252675" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

It is already stated that an Order is abstract and I think as developers we all know that abstract classes cannot be instantiated so this feels a bit redundant to me
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4220675284" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Okay will do
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4220969867" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

done
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4220971378" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

done
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4221316494" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

done
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4221423343" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

done
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4221424453" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

done
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/19#discussion_r4225970446" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

okay done
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/24#discussion_r4255190462" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Okay yeah that makes sense, will refactor it
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/24#discussion_r4255381549" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Refactor done
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/31#discussion_r4291642122" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Yep that's true, removed the redundant assertions
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/31#discussion_r4291656465" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Alright I’ll move it immediately after reduceCount and keep it as an explicit snapshot invariant
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/34#discussion_r4348934309" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

It is deliberately out of the diagram as including it made it unnecessarily complex and long. The main goal of the sequence diagram is to show the approval sequence, hence I chose to omit the unimportant detail from the diagram and explain as text instead.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/34#discussion_r4348989672" expanded>
<div slot="header">

**24 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

I agree with cutting out the repetition of “restoring doesn’t replay transitions or change stock”. As for the length of the "Design concepts" section, I decided to have the design concepts be slightly wordy to properly explain the details not fully shown in the class diagram.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/54#discussion_r4410386128" expanded>
<div slot="header">

**25 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Yep forgot to do that
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/54#discussion_r4410397113" expanded>
<div slot="header">

**26 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Good catch, forgot to push my UG local commit.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/54#discussion_r4410568861" expanded>
<div slot="header">

**27 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Yep elaborated
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/73#discussion_r4441539058" expanded>
<div slot="header">

**28 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Double quotes are currently reserved for grouping inventory names containing spaces, particularly in `inv rename OLD_NAME NEW_NAME`. Supporting quotes in the middle would require an escaping convention and consistent handling across all commands that accept inventory names which I prefer keeping out of the scope for now. 

I think it's okay for users to just type `12 in` instead of `12 "`. Agreed on the error being misleading though, will change it as suggested
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 25. VISH..AMAI `@KRAZYZECTRON` (**11** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/37#discussion_r4355958349" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should this be toLowerCase(Locale.ROOT)? Without a locale, "TITLE".toLowerCase() becomes "tıtle" (dotless i) on a computer set to Turkish, so `sort TITLE` wouldn't match. Tag.normalise uses Locale.ROOT for the same reason.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/37#discussion_r4355961200" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Would Comparator.comparingInt(SortOrder::playTimeForSorting) work here? It avoids boxing each int and matches the comparingInt style used in PLAYERS.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/34#discussion_r4356002902" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should extra spaces inside the keyword be collapsed? I tried `find ticket  to` (two spaces) and it found nothing, even though "Ticket to Ride" exists. Something like arguments.trim().replaceAll("\\s+", " ") would make the search match however many spaces are typed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/34#discussion_r4356006710" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Minor, for consistency with the SortOrder comment on #37: would toLowerCase(Locale.ROOT) be better here and on the title, so the search behaves the same on every computer's language settings? Tag.normalise uses Locale.ROOT.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/39#discussion_r4413438467" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Since tags were added there’s also an optional fifth TAGS field. Maybe add “followed by an optional TAGS field” so it matches the Storage section? (not blocking)
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/46#discussion_r4413481115" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Small question (not blocking): would a short note help here that Integer.MAX_VALUE is only used inside the comparator and is never shown or saved? Otherwise readers might think it’s stored as the play time.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/41#discussion_r4413635786" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Minor: this file already has //@@author Xandurs on line 1, which covers everything below it. Is this second one needed? Could it be removed?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/41#discussion_r4413640249" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice touch, not rewriting the data file when nothing changed. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/41#discussion_r4413645427" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

help now shows /time MINUTES|none, but docs/UserGuide.md still shows the old format, both in the “Editing a game” section and in the Command Summary. Could the UG be updated to match, with an example such as edit 1 /time 45 and edit 1 /time none? The UG is supposed to match the release.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/48#discussion_r4414004790" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good point to include, parseIndex is reused by edit, tag and untag now, so this shows the impact beyond your own features.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/48#discussion_r4414007688" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Small check: is 44 the count on the latest master? Some test files (e.g. ParserTest) were changed by other PRs tonight, so it might be worth re-counting before the final PPP so the number matches what graders see.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/61#discussion_r4439175396" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Done in 69fb79e: isAvailable() now includes isMarkedUnavailable(), unavailable games show as (unavailable: damaged), and the keyword list lives in UnavailableReason.keywords().
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/61#discussion_r4439177871" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Good catch, it now says ‘Did you forget /reason?’ (with a test)
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/61#discussion_r4439179650" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Widened every row so they all line up, and synced the UG copy (it was also missing rate/unrate)
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/61#discussion_r4439182548" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added FINE log lines after saving in both commands.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/62#discussion_r4439228138" expanded>
<div slot="header">

**16 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

giveback now refuses gifts with ‘X was a gift from Y, so there is nothing to give back. Use delete…
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/62#discussion_r4439229711" expanded>
<div slot="header">

**17 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

giveback now removes the game, so filter/pick stop suggesting it. I kept ‘mark unavailable’ as an alternative in the DG’s design considerations.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/62#discussion_r4439230636" expanded>
<div slot="header">

**18 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Changed: isSameRecord(...) runs first, and recordLender is only called after it.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#discussion_r4450282541" expanded>
<div slot="header">

**19 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added all four (notplayedin, lentout, tags, unrate), mostly using your wording.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#discussion_r4450284352" expanded>
<div slot="header">

**20 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Good catch, it now says “play sessions, ratings, difficulty, availability and who has the game”
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#discussion_r4450286970" expanded>
<div slot="header">

**21 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added steps for help, find, lentout, filter /notplayedin, tag/untag, tags and sort, and checked each expected result against a JAR built from master. I put sort in its own section after the other steps, since it renumbers the games.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#discussion_r4450287939" expanded>
<div slot="header">

**22 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Agreed, changed it to “Over many tries, Azul is likely to come up more often than the others.”
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#discussion_r4450288657" expanded>
<div slot="header">

**23 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Done, it now says games keep their list numbers, so with the sample data the list goes 1, 2, 4, 5.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/issues/10#issuecomment-6182643536" expanded>
<div slot="header">

**24 :octicon-comment:** %%(other comment)%%
</div>

Feature implemented in #18
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/59#issuecomment-6568802292" expanded>
<div slot="header">

**25 :octicon-comment:** %%(other comment)%%
</div>

@MohamedFarsat #50 is now merged, but YY changed it after you built on it (`lent=NAME` named field, `isAvailable()`, `filterAvailableByPlayers`, `lentout` rename). So #59 now conflicts with master in `Game.java` and `PickCommandTest.java`. Could you merge master into your branch, fix those two files, and push? Your weighted pick should stay as it is, since `pick` now chooses from `filterAvailableByPlayers` and lent games are already left out before your weighting runs. Code freeze is 14:00 today, so please push as soon as you can and I'll merge it straight after.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#issuecomment-6593893538" expanded>
<div slot="header">

**26 :octicon-comment:** %%(other comment)%%
</div>

> Team checklist before the 14:00 deadline today, from checking the current master ([57ed538](https://github.com/AY2627S1-CS2113-T11-4/tp/commit/57ed538486f6216c18f759181b39651a777c6d81)):
> 
> Must do
> 
> 1. v2.1 release: the latest release is still v2.0 (29 Oct). Once the last PRs are merged, someone needs to tag v2.1 on master, attach [T11-4][GameVault].jar, and submit the JAR plus the UG and DG PDFs on Canvas. Who is taking this?
> 2. Merge this PR: until it is merged, master still has template placeholders for the DG target user profile, value proposition, NFRs and manual testing, and the website home page.
> 3. DG Acknowledgements (line 5) is still "``{``list here sources of all reused/adapted ideas...``}``", even after this PR. Suggested: the SE-EDU AddressBook-Level3 DG structure, JUnit 5, the Shadow Gradle plugin and PlantUML.
> 
> Should do if there is time 4. The root README.md is still the template ("This is a project template for a greenfield Java project. It's named after the Java mascot Duke..."). 5. The DG has no architecture or design overview. "Design & implementation" starts straight at "Edit feature", with no diagram or summary of the main components (Parser, Command, Game/GameList, Storage). 6. The DG Edit feature section (line 10) says edit changes "a game's title and/or player range", but edit now also handles time, difficulty and tags. 7. No CI checks ran on this PR. Can someone confirm the Java CI workflow still triggers on PRs before the final merges? 8. docs/team/johndoe.md is a leftover template file. It is not linked from About Us, so it is harmless, but it could be deleted.
> 
> Also, remember everyone needs to submit their own PPP PDF on Canvas ([T11-4][Your Name]PPP.pdf). The overview plus summary has a 2-page limit.

Thanks for this. Done in this PR: Acknowledgements (3), the root README (4), johndoe.md (8), and the Edit section wording (6). For 6, edit now covers play time and difficulty, but not tags: EditCommand keeps tags unchanged and points to tag/untag. One correction on the Canvas file names: the course format uses the full team ID, so it should be [CS2113-T11-4][GameVault].jar and [CS2113-T11-4][Full Name]PPP.pdf, not [T11-4]. On CI (7): the workflow triggers on pull_request, but no run shows up for this branch. It’s docs-only and master CI passes, so it shouldn’t block the merge. I’m leaving the architecture overview (5) out, since the course allows leaving out the Architecture section with no penalty.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/69#issuecomment-6593897871" expanded>
<div slot="header">

**27 :octicon-comment:** %%(other comment)%%
</div>

> LGTM overall. I ran every step in the manual testing section against a JAR built from the current master, and all the expected results match what the app prints. The filter example in the value proposition works too.
> 
> The PR says it replaces the DG's template placeholders, but Acknowledgements (line 5) still has "``{``list here sources of all reused/adapted ideas...``}``". Could you fill it in, e.g. the SE-EDU AddressBook-Level3 DG structure, JUnit 5, the Shadow Gradle plugin and PlantUML?

Thanks for running through all the steps! Filled in Acknowledgements with the tP template, the AB3 DG structure, JUnit 5, the Shadow plugin and PlantUML.

</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 26. JIAN..SIYU `@irisiyuj` (**11** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/15#discussion_r4228947758" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice use of a RecordingUi subclass to capture output without touching System.out.
This keeps tests fast and parallel-safe.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/15#discussion_r4228951386" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good coverage: attached vs separated units, multi-word names, decimals, overflow, invalid quantity, and setQuantity preserving previous value.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/15#discussion_r4228970213" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The regex captures an optional unit directly attached to the number, which is good.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/15#discussion_r4228979746" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

trim() is called twice here. Extracting String trimmed = ingredientText.trim();
would be slightly cleaner and avoid recomputing.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/17#discussion_r4250474067" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

GTM overall. Centralising logging in AppLogger keeps WhatsCooking clean, and redirecting logs to a file (instead of the console) protects the user-facing output
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/17#discussion_r4250486077" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

ExitCommand is now properly covered, including the `exit` alias and the non-exit default. The input/actual/expected comment style is a nice touch.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/17#discussion_r4250522535" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good coverage of the exit alias. This is exactly the kind of thing that would silently break if someone refactored the switch in Parser.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/17#discussion_r4250540211" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

 Clean coverage of the constructor state, insertion order, and toString format. The input/actual/expected comments are a nice convention.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/45#discussion_r4371548326" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Here we are creating a deep copy of the Recipe and all its Ingredient objects every time the filter checks a recipe. Since matches might be called for every recipe in the list, this could cause significant performance and memory overhead?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/45#discussion_r4371553060" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The logic here uses equalsIgnoreCase for matching ingredient names. However, we recently added plural-normalization logic (e.g., "egg" matches "eggs") in the StockList class.
Should we reuse that logic here? Otherwise, if a recipe requires "1 egg" and the stock has "3 eggs", this filter will falsely report that we don't have enough, which would be inconsistent with how stock remove works.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/45#discussion_r4371555623" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Looks good. The use of the Strategy pattern for filters (`NameFilter`, `IngredientFilter`, `StockFilter`) makes the code highly extensible and clean. The `FilterFactory` nicely centralizes the parsing logic.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 27. LIM ..JING `@LimZiJing` (**10** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/24#discussion_r4184957786" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good job abstracting the user interface into its own UI class. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/24#discussion_r4184994992" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Can we make this `final` as it is a constant and abstract it on top?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/50#discussion_r4272828158" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Can possibly abstract this into a GameList class containing an ArrayList of Games in future. Should be fine for now.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/50#discussion_r4272876517" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Might need to change this in the future to accept `gameId` as an argument, like `playgame 1`. gameId is defined in each of their class currently, probably needs to be updated when we get a `GamesList` class.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/71#discussion_r4293915546" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Since ArithmeticProblem is only used in CalculatorGame, should ArithmeticProblem be a package-private class or a private static class?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/88#discussion_r4334665914" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good job separating the BattleShipBoards into a separate class
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/88#discussion_r4334669020" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good use of enums here!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/122#discussion_r4390767533" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Maybe can consider separating this story into its own class or read from a file for better modularity?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/150#discussion_r4420939902" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Looks neat, but is there a need for a constructor for the enemy board + player board?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/150#discussion_r4420942459" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Following up from battleship, do we need constructors for the board?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/48#discussion_r4268519597" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

WordleGame implements Game, so if WordleGame is non abstract it needs to have the handleInput(String) and isFinished() methods as required in Game. Since this is just a skeleton I did not include those methods and had to make the class abstract for now.

When the methods are implemented we can remove the abstract
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 28. MOHA..SARI `@MohamedFarsat` (**10** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/15#discussion_r4256223520" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good use of an assertion here to catch programming errors early. It makes it clear that the Parser is responsible for passing a valid game.


</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/15#discussion_r4256240057" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good idea keeping the usage format in one constant and reusing it in the Parser's error messages. If the format changes, there's only one place to update.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/15#discussion_r4256247619" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good handling of the edge case where min equals max, so it shows "Chess (2 players)" instead of "Chess (2-2 players)".
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/15#discussion_r4256256264" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good test coverage of the invalid cases: zero, max &lt; min, and non-numeric input.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/26#discussion_r4348597840" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Being able to give fields in any order is user-friendly, and it neatly rejects repeated fields like /min 2 /min 3.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/26#discussion_r4348606138" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good decision to check this in execute() against the game's current values. edit 1 /min 9 is correctly rejected when the max is 6.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/26#discussion_r4348619151" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice catch keeping the play time when editing, and there's a test for it.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/58#discussion_r4431593001" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good job rejecting a count outside the game's player range, with a comment explaining why. The error message also tells the user exactly how to fix it with edit. Very user-friendly.


</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/58#discussion_r4431595508" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Really like the KEY=VALUE design for new fields. Old data files still load unchanged, and we have one clear place to add their own fields instead of piling on numbered columns. Rejecting unknown or repeated keys, instead of silently dropping them, is a nice touch for hand-edited files.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/58#discussion_r4431596963" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice use of passing today in as a parameter. It makes the "no future dates" and default-date behaviour testable without depending on the real clock. Using strict LocalDate.parse so 2026-02-30 is rejected rather than adjusted is a good catch too.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 29. LIM ..AVIN `@gavinlimsh` (**9** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/25#discussion_r4278509219" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice use of LOGGER.fine() for performance optimization.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/25#discussion_r4278522289" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good assertion check before updating the inventory state.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/25#discussion_r4278524947" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good use of easy to read comments for debugging purposes.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4347227196" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should the loan capture the borrower details that it was created with and not keep a live contact object that could be changed elsewhere? This could lead to loan history becoming misleading later on.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4347246269" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The class is managing loan state and printing outputs directly. Is it better to leave the manager to return a result or message, then leave the actual printing to another class?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347284658" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I think it should be //@@author lokwx outside of the JavaDoc comments.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347309995" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice touching having the list show current stock alongside each request, making it easier to use and see whether a request is realistic before acting on it.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/45#discussion_r4347338625" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Do u think its better to let the user know that the list has been updated after any add/ delete so that they do not delete the wrong row?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/47#discussion_r4356481884" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good job updating the Developer Guide and making it more comprehensive!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4365081510" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks for pointing it out, I have edited the new changes in my latest commit.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4365083372" expanded>
<div slot="header">

**11 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks for pointing it out, I have edited the new changes in my latest commit.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4365083646" expanded>
<div slot="header">

**12 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks for pointing it out, I have edited the new changes in my latest commit.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4365084085" expanded>
<div slot="header">

**13 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks for pointing it out, I have edited the new changes in my latest commit.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4365084420" expanded>
<div slot="header">

**14 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks for pointing it out, I have edited the new changes in my latest commit.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4365084682" expanded>
<div slot="header">

**15 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks for pointing it out, I have edited the new changes in my latest commit.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/25#issuecomment-6163110051" expanded>
<div slot="header">

**16 :octicon-comment:** %%(other comment)%%
</div>

Looks good for defensive programming!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/issues/50#issuecomment-6366266431" expanded>
<div slot="header">

**17 :octicon-comment:** %%(other comment)%%
</div>

Will work on this! Thanks for reminding us!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/issues/49#issuecomment-6366272590" expanded>
<div slot="header">

**18 :octicon-comment:** %%(other comment)%%
</div>

Good examples for the rest of us to follow!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/56#issuecomment-6414157955" expanded>
<div slot="header">

**19 :octicon-comment:** %%(other comment)%%
</div>

Good explanation of the difference between add-p and delete-p quantities. The worked example makes it clear that adding uses a per-attendee quantity, while deleting removes a total quantity. This helps to avoid confusion when working on the preparation feature.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/57#issuecomment-6414177402" expanded>
<div slot="header">

**20 :octicon-comment:** %%(other comment)%%
</div>

Nice use of the empty author tags to mark where your sections end. This keeps the preparation tags from extending into the other methods, such as getTotalAvailableQuantity.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/58#issuecomment-6436649836" expanded>
<div slot="header">

**21 :octicon-comment:** %%(other comment)%%
</div>

Looks good and resolved the conflicts!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/62#issuecomment-6467346098" expanded>
<div slot="header">

**22 :octicon-comment:** %%(other comment)%%
</div>

Looks good!
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 30. NG Z.. HOU `@nathanng-boop` (**8** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/16#discussion_r4258279700" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Our product is CLI-only with typed commands (no GUI) and we decided not to ship sample data or are we going to have sample data as well? Not blocking for this skeleton PR, but worth fixing before v1.0.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#discussion_r4371160401" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[blocking] targetGPA prints with System.out.println and returns void. In our architecture only ChatInterface prints: commands return a Response, and Student methods return values or throw (same feedback hadang gave on my edit PR)

Suggestion: return the result instead
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#discussion_r4371170179" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[blocking] calculateGpa() is printed as a raw double, so something like 4.3333333333 would show every digit. GpaCommand uses %.2f.

Suggestion: String.format("Current GPA: %.2f over %d MCs.", currentGpa, currentMCs)
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#discussion_r4371185679" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[blocking] Minor adjustment: There's no space before "(About", so the output reads "...average grade point of 4.75(About A)". Please also format the numbers with %.2f here and in the unreachable message on line 327 (the best achievable GPA prints as a raw double). 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#discussion_r4371185741" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[suggestion] Your question about merging the two functions: yes, I think we can remove the duplication, but with two small methods rather than one merged function. Extract the rule "counts toward GPA" (!module.isSu() && module.getGrade().isAffectsGpa()) into a private method used by calculateGpa, calculateTotalCredits and a new calculateTotalGradePoints. Then calculateGpa = points / credits, and targetGPA can use points and credits directly instead of calculateGpa() * currentMCs. That avoids computing GPA twice. If the rule ever changes (for example how CS/CU are treated), there's one place to update.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#discussion_r4371192907" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[suggestion] Validation: (1) "must between" should be "must be between". (2) One combined message doesn't tell the user which input is wrong. Separate checks (target, remaining MCs) with their own messages would help. (3) target &lt;= 0 rejects 0.0, but the message says "between 0.0 and 5.0", which reads as inclusive. Please pick one and add tests at the boundaries (0.0, 5.0, 5.01). 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#discussion_r4371206540" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[suggestion] The tests check fragments with contains(), which is why the missing space before "(About" slips through. Once the output moves into a Response (comment on Student.java line 311), please assert the full expected message with assertEquals. Missing cases: an empty module list, the 0.0 and 5.0 boundaries, and a student with an S/U-ed module or a CS/CU grade (to prove calculateTotalCredits excludes them).
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/47#discussion_r4399931652" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

[blocking] This throws a NullPointerException for any unplanned module, because getSemester() returns null until `plan` is used. With one unplanned module in the list, `filter y/2 s/1` ends in the generic "Error detected" message. Swapping the sides fixes it: `semester.equals(module.getSemester())` (Semester is a record, so equals(null) is just false). Please add a test where planned and unplanned modules are mixed, since that's the usual state of the list and it would have caught this.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/20#discussion_r4272143144" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

editModule no longer prints. It returns the edited module, and EditCommand returns a Response for ChatInterface to print.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/20#discussion_r4272150015" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Replaced the println calls with exceptions: getModule throws InvalidIndexException, and I added EditException for the other cases.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/20#issuecomment-6145077279" expanded>
<div slot="header">

**11 :octicon-comment:** %%(other comment)%%
</div>

Waiting for #16 to merge, then I’ll sync this branch.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/38#issuecomment-6364857813" expanded>
<div slot="header">

**12 :octicon-comment:** %%(other comment)%%
</div>

CI isn't running because GitHub Actions is disabled on our team repo. I ran `./gradlew build` locally on the latest commit and it passes (checkstyle and all tests). Please review first, and we'll wait to merge as we fix this issue.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/41#issuecomment-6440965887" expanded>
<div slot="header">

**13 :octicon-comment:** %%(other comment)%%
</div>

The DG looks good to me. One small suggestion: could the PR title start with a verb in the imperative mood, like "Add ..."? This matches the Git commit subject convention and our other PR titles. 
Suggestion: "Add Developer Guide sections for add, list, target and filter commands"

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/41#issuecomment-6441083726" expanded>
<div slot="header">

**14 :octicon-comment:** %%(other comment)%%
</div>

Also for future commits, follow the subject convention and make it imperative.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/45#issuecomment-6463371396" expanded>
<div slot="header">

**15 :octicon-comment:** %%(other comment)%%
</div>

CI checks currently unsuccessful, please fix before we continue with merging.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/41#issuecomment-6463957926" expanded>
<div slot="header">

**16 :octicon-comment:** %%(other comment)%%
</div>

Okay, I'll proceed to merge.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/issues/34#issuecomment-6464930739" expanded>
<div slot="header">

**17 :octicon-comment:** %%(other comment)%%
</div>

Thanks for checking @LCY-0976 . Let's keep #34 to `filter y/YEAR s/SEM` so this PR stays small, and I'll track `filter unplanned` as a separate enhancement issue.  To make that easy to add afterwards, it would help if the filtering logic sits in Student and returns each matching module together with its number in the full list, rather than being written inside the command's output code.

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/issues/44#issuecomment-6467572578" expanded>
<div slot="header">

**18 :octicon-comment:** %%(other comment)%%
</div>

If nothing is wrong, we can just close this issue. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/48#issuecomment-6468901448" expanded>
<div slot="header">

**19 :octicon-comment:** %%(other comment)%%
</div>

Thanks for adding the DG and UG for filterModule. A few small things: (1) this PR is from your fork's master branch. Our workflow (Appendix E) asks for a separate branch per PR, so please use one for your next PRs (e.g. `34-filter-docs`), because commits you push to master afterwards would also end up here. (2) CI hasn't run on this PR (Checks is empty). Could you close and reopen it to trigger the checks?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/47#issuecomment-6468952021" expanded>
<div slot="header">

**20 :octicon-comment:** %%(other comment)%%
</div>

I'll close and reopen this PR to trigger the checks.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/47#issuecomment-6468986585" expanded>
<div slot="header">

**21 :octicon-comment:** %%(other comment)%%
</div>

Looks good to me now, I'll proceed with merging.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/49#issuecomment-6469062578" expanded>
<div slot="header">

**22 :octicon-comment:** %%(other comment)%%
</div>

Oh, I meant can reopen the one you closed, and I think these are the wrong commits for this PR. I will just reopen the one you closed just now to trigger the checks.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/51#issuecomment-6500167668" expanded>
<div slot="header">

**23 :octicon-comment:** %%(other comment)%%
</div>

Okay looks good, I'll merge.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/52#issuecomment-6500187136" expanded>
<div slot="header">

**24 :octicon-comment:** %%(other comment)%%
</div>

Thanks for adding the these test coverage. Looks good to me.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/53#issuecomment-6500824082" expanded>
<div slot="header">

**25 :octicon-comment:** %%(other comment)%%
</div>

Looks good!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/58#issuecomment-6514922060" expanded>
<div slot="header">

**26 :octicon-comment:** %%(other comment)%%
</div>

Thanks for fixing this minor error. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/60#issuecomment-6515233885" expanded>
<div slot="header">

**27 :octicon-comment:** %%(other comment)%%
</div>

Okay looks good. I'll merge.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 31. GARG..AMIT `@SanchitGarg08` (**8** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/31#discussion_r4291522599" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The if block just above already throws when count > available, so this assert can never fail. Maybe drop it, or keep only the asserts that check things the code doesn’t already enforce.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/31#discussion_r4291524661" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice idea, but L239 already checks that exported is a separate object from existing, so reduceCount can’t change it. If you want to keep this check, it might fit better right after existing.reduceCount(count) with a clearer message, e.g. “Export snapshot must not be affected by stock reduction.”
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/34#discussion_r4348826299" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The “Design concepts” section is long, and some of it repeats the “Implementation details” list right below it. For example, “restoring doesn’t replay transitions or change stock” appears twice (lines 232–233 and 238–239). I’d cut each bullet down to 1–2 sentences and leave the details to the list.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/34#discussion_r4348833475" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Sequence diagram: step 1 in the text says process calls requireInsideInventory(state) and then hands off to approveOrder. The diagram has neither; Processor goes straight to getOrders(). Either add approveOrder as a self-call on Processor (a nested activation bar), or reword step 1 so it doesn’t read like a walkthrough of the picture.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/36#discussion_r4356748665" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

OrderHandlers now depends on ItemHandlers for requireItem, countOrDefault and typeOrEmpty, so the handlers are coupled to each other instead of only to shared helpers. requireInventory already lives in StateGuards. Could requireItem and requireOrder move there too, and the two arg helpers into a small shared helper class? Then every handler depends only on shared code, and lookup errors stay in one place.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/48#discussion_r4396477978" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

changeState finds the order’s inventory by name. If I delete Shop and later create a new, unrelated Shop, old orders act on the new one. I tried import Pen --count=5, inv delete Shop, inv add Shop, approve 1, deliver 1: the new Shop got 5 Pens it never ordered. A pending export rejected now would also refund stock into the wrong inventory. Could pending orders of a deleted inventory be closed when it’s deleted, or could orders hold an id instead of a name? At minimum, the Developer Guide should say this is intended.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/48#discussion_r4396478838" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

After deleting an inventory, its pending export can’t be rejected or cancelled (“Inventory Shop no longer exists.”). It can still be approved and delivered. So the only way to close it is to deliver stock that no longer exists, and an approved one can never be cancelled. Could reject/cancel still change the state, skip the refund, and say so (e.g. “Rejected order 1. Shop no longer exists, so no stock was returned.”)? Or should approve refuse it too, for consistency?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-4/tp/pull/73#discussion_r4441392401" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Names with a quote in the middle are now rejected. A name like 12" Pipes used to work and now fails. The error, “Missing opening quote”, is also misleading when the quote is in the middle (New" Shop). Something like “Unexpected \" in inventory name” would be clearer. 
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 32. THOW..ALEB `@CalebThow` (**7** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/26#discussion_r4111659681" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Your program's output actually includes 4 leading spaces (indentation) for every line, but your test assertion expects the text to start flush against the left margin with zero spaces.

The Exact Mismatch:

Expected (No indentation):
"Sales (1):"

Actual (4 spaces indentation):
"    Sales (1):"

I have highlighted the related code in the test file in another comment.

Maybe you can standardise to either use indentation for both the Ui.java and UiTest.java, or no indentation for both. Hopefully that fixes the error in the build check.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/26#discussion_r4111666636" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

This comment is related to my comment above.
The expected output in UiTest.java does not have indentation as shown here while UiTest.java uses printIndent().
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/27#discussion_r4111685617" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I believe the reason for build check error is due to the same reason as PR #26 (Indentation vs no indentation).
Hopefully it will fix the error in both PRs.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/49#discussion_r4268654616" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that you added your commands in the command summary with simple labels and command format
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/49#discussion_r4268748219" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Description and format of command is detailed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/74#discussion_r4385001515" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

PPP appears to be well-formatted, meet the page limit and contain the required sections.
Is this "TODO:" a placeholder or supposed to be here?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/102#discussion_r4435341596" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

appropriate naming convention used for boolean variable
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 33. KOH .. HOW `@ka-how` (**7** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/17#discussion_r4182113148" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Great attention to detail with deterministic sorting! Adding .thenComparingInt(Task::id) as a secondary tie-breaker ensures the scheduler produces consistent, reproducible allocations across runs even when multiple tasks share the exact same deadline.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/17#discussion_r4182125891" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Great implementation on appendMerged!

Merging sequential, contiguous slots on the fly keeps the resulting ScheduleView clean and human-readable without needing an extra post-processing pass. Checking both identity (reference, name) and kind ensures distinct back-to-back blocks aren't accidentally swallowed together. It's clean, robust, and handles edge cases gracefully.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/23#discussion_r4214231070" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how this exercises the final usable ID and then checks counter exhaustion. Verifying that the existing commitment and counter remain intact makes the boundary behavior especially clear.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/24#discussion_r4225927832" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice use of the split limit to preserve pipes in the final name field. This keeps the format simple while allowing names containing the delimiter.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/26#discussion_r4244562361" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Great check verifying both the returned candidate snapshot and the original snapshot, along with asserting that the returned list is unmodifiable. Solid immutability verification.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/30#discussion_r4257932232" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Solid test coverage here. I like that you tested both the serialization round-trip and downstream planner behavior (partial allocation & successive week recurring blocks). The isolated temp directories keep it clean and deterministic. LGTM!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/34#discussion_r4266281551" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Great call adding @Isolated and documenting the exact justification. Modifying java.util.logging root/service handlers during parallel test runs is a classic source of intermittent CI failures. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/1#issuecomment-5890134869" expanded>
<div slot="header">

**8 :octicon-comment:** %%(other comment)%%
</div>

Close #2 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/73#issuecomment-6356900869" expanded>
<div slot="header">

**9 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/75#issuecomment-6356929131" expanded>
<div slot="header">

**10 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/77#issuecomment-6357543030" expanded>
<div slot="header">

**11 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/109#issuecomment-6433279919" expanded>
<div slot="header">

**12 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/110#issuecomment-6434237185" expanded>
<div slot="header">

**13 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/111#issuecomment-6434245981" expanded>
<div slot="header">

**14 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/112#issuecomment-6434246370" expanded>
<div slot="header">

**15 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/113#issuecomment-6434246622" expanded>
<div slot="header">

**16 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/114#issuecomment-6436142158" expanded>
<div slot="header">

**17 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/116#issuecomment-6438857608" expanded>
<div slot="header">

**18 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 34. TAN .. JUN `@J-unn-y` (**6** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/30#discussion_r4272430148" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

nice, the logs make the reason for exiting clear
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/30#discussion_r4272484052" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice job centralizing the inventory invariant checks in one method.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4375886682" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice use of strict date checking. Impossible dates like `31 February 2026` are rejected instead of quietly turning into a different date. Your `constructor_pastLeapDayAndToday_accepts` test also covers the leap-day case. 👍
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4375886904" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good idea to check the contact *before* touching the stock. If the contact was deleted, the command fails without changing anything, so stock can never be deducted for a report that never gets saved. 👍
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4375887096" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that the list shows three clear contact states: a real contact, "Not assigned", or "Unavailable (contact deleted)". The user can see at a glance whether someone is handling the repair. 👍
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/52#discussion_r4375887288" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The message "All units restored to inventory." is really helpful. It tells the user straight away that `delete-b` puts the stock back, so nobody is surprised when `list-i` goes up. 👍
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/25#issuecomment-6168552135" expanded>
<div slot="header">

**7 :octicon-comment:** %%(other comment)%%
</div>

nice test cases!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/23#issuecomment-6168570240" expanded>
<div slot="header">

**8 :octicon-comment:** %%(other comment)%%
</div>

excellent defensice programming!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/pull/22#issuecomment-6168585152" expanded>
<div slot="header">

**9 :octicon-comment:** %%(other comment)%%
</div>

nice JUnit Tests!
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 35. LE H..DANG `@dung0-o` (**5** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/17#discussion_r4227067677" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Our tP is constrained to only one user: https://nus-cs2113-ay2627-s1.github.io/website/admin/tp-constraints.html

So maybe this `Student.java` class might not be needed. Should we keep it though?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/17#discussion_r4227129419" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Yea, but because we are only working with a single user, there is no need to have an instance of user, and not sure if it violates the [Constraint-Single-User](https://nus-cs2113-ay2627-s1.github.io/website/admin/tp-constraints.html#constraint-single-user)
> Constraint-Single-User
> The product should be for a single user (i.e., not a multi-user product).
> Not allowed: Application running on a shared computer and different people using it at different times.
> Not allowed: The data file created by one user being accessed by another user during regular operations (e.g., through a shared file storage mechanism).
> Reason: multi-user systems are hard to test, which is unfair for peer testers who will be graded based on the number of bugs they find.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/17#discussion_r4227229244" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

@itsDoodlez @nathanng-boop Sorry, I might need one of your inputs as well, should we keep it?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/20#discussion_r4259371938" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Maybe we shouldn't use `System.out.println()` here, and instead keep the output handling in the `EditCommand` and `ChatInterface`.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/20#discussion_r4259392962" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Ditto, instead of `System.out.println()`, make it throws an custom `ChatGpatException` instead. `ChatInterface` already handles printing the output for Exception.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/16#discussion_r4258408592" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks for noticing that. Yea, that's a mistake. Fixed in 564823f
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/3#issuecomment-5924145006" expanded>
<div slot="header">

**7 :octicon-comment:** %%(other comment)%%
</div>

Good change
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/17#issuecomment-6075174465" expanded>
<div slot="header">

**8 :octicon-comment:** %%(other comment)%%
</div>

Your CI job failed, due to failing the checkstyle, I think.

Run `./gradlew checkstyleMain checkstyleTest` locally to see the details then fix please.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 36. ZOU ..YANG `@yy261` (**5** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/61#discussion_r4438625512" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Once merged, could isAvailable() become !isLent() && !isMarkedUnavailable()? Then filter and pick pick it up automatically.

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/61#discussion_r4438627393" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Lent games show (lent to Alice) but unavailable ones show - unavailable: damaged. A game that’s both would show two different styles. Should we match them, e.g. (unavailable: damaged)?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/61#discussion_r4438631577" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

reasonKeywords() loops over the keywords, and UnavailableReason#describeKeywords() already does something similar. Could the list live in the enum, so USAGE and the error messages share it?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/63#discussion_r4442647523" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The other notes say “N game(s) for 4 players were left out because…”, while this one says “N game(s) were hidden because…”. Should the wording match? Also, the untimed note (line 112) and the lent note (line 122) don’t know about /notplayedin. So a game played yesterday that has no play time, or is lent out, gets mentioned as if it would otherwise have been shown. Should those notes skip recently played games?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-4/tp/pull/63#discussion_r4442659645" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

sort still uses the old formatNumberedList, so right after sort the same games show without “last played”. Is that intended, or should they match?
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 37. THAM.. JIE `@DemiSushi` (**5** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/76#discussion_r4389576760" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good readability, organize well and inline alongside with the current userguide
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/76#discussion_r4389597464" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good use of BigDecimal to avoid the money calculation error.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/76#discussion_r4389623744" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Ensure to add a regression test for excess payment to minize amount of bugs
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/77#discussion_r4389660046" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Like the change on assertTrue to assertEquals, simplifies the code and makes it more readable.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/78#discussion_r4389685233" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Nice to change bye to exit as bye does sound informal. Could I check with you if we are changing the command list to exit, is the command help updated according to the exit
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/63#issuecomment-6308234649" expanded>
<div slot="header">

**6 :octicon-comment:** %%(other comment)%%
</div>

In Parser.splitToPrefix, use the supplied prefixPattern rather than ORDER_PREFIX_PATTERN. Both patterns currently match, but ignoring the parameter makes the helper misleading.

Update the PR title and description to reflect the edit and discount implementations as well as documentation. The description mentions sequence diagrams, but I could not find them in the changes.

Otherwise, there is a good separation of responsibilities, with clear validation and useful tests.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/62#issuecomment-6308320955" expanded>
<div slot="header">

**7 :octicon-comment:** %%(other comment)%%
</div>

Good use of BigDecimal for discount calculations and tests covering rounding and discount replacement.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/61#issuecomment-6308343471" expanded>
<div slot="header">

**8 :octicon-comment:** %%(other comment)%%
</div>

Good separation of validation from updates, with useful tests confirming that rejected edits leave the order unchanged.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/84#issuecomment-6473123231" expanded>
<div slot="header">

**9 :octicon-comment:** %%(other comment)%%
</div>

No comments, looks good, like the documentation being short and straight to the point
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/121#issuecomment-6581311845" expanded>
<div slot="header">

**10 :octicon-comment:** %%(other comment)%%
</div>

Looks good. Nice job fixing the issue
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/135#issuecomment-6595253262" expanded>
<div slot="header">

**11 :octicon-comment:** %%(other comment)%%
</div>

PPP last line about "To Be Updated" should that be removed or added more context?

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/135#issuecomment-6595261146" expanded>
<div slot="header">

**12 :octicon-comment:** %%(other comment)%%
</div>

The diagram’s getStocks() call should be replaced with getSortedByName() directed to ProductList due to the changes
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 38. DARR..HONG `@Darren50` (**5** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/25#discussion_r4236011036" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Looks good to me. Returning a new snapshot preserves the original state, commitments and commitment counter. This lets the dispatcher save the candidate before publishing the change, so a failed save does not consume a task ID or change the live state.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/25#discussion_r4236011322" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good regression test. Checking the next addition after deleting the last task verifies that IDs are not reused even when the task list becomes empty. This matches our User Guide’s stable-ID behaviour.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/25#discussion_r4236011402" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Looks good to me. Using IDs 2, 7 and 10 checks numeric ordering, while including an overdue task verifies that listing does not silently hide unfinished work. The assertions also check that the original order is preserved and the returned list cannot be modified.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/29#discussion_r4257663390" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Looks good to me. Handling syntax errors separately lets users receive the relevant usage hint, while validation and save errors allow them to correct the problem and continue. Avoiding a broad catch also means unexpected programming errors are not hidden as ordinary input errors.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/29#discussion_r4257665305" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Looks good to me. Saving the candidate before publishing it keeps the existing tasks, commitments and current plan unchanged if saving fails. Sharing this method across the mutation commands also keeps their transaction handling consistent.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/issues/37#issuecomment-6283674224" expanded>
<div slot="header">

**6 :octicon-comment:** %%(other comment)%%
</div>

Duplicate with issue 38
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/69#issuecomment-6331419345" expanded>
<div slot="header">

**7 :octicon-comment:** %%(other comment)%%
</div>

LGTM!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/92#issuecomment-6408711462" expanded>
<div slot="header">

**8 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/117#issuecomment-6459964753" expanded>
<div slot="header">

**9 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/119#issuecomment-6501454543" expanded>
<div slot="header">

**10 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/125#issuecomment-6541990433" expanded>
<div slot="header">

**11 :octicon-comment:** %%(other comment)%%
</div>

Superseded by #126 after renaming the source branch.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 39. YUE ..SHUA `@j-122` (**4** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/48#discussion_r4268417592" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Why is the class abstract?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/48#discussion_r4269095109" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Ok understood

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/144#discussion_r4413752754" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should the field name be the same as the getter?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/150#discussion_r4422276393" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

allShipsSunk() was changed earlier to areAllShipsSunk().

Should the conditional block for the computer winning also be considered and implemented in the diagram?

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/issues/127#issuecomment-6537536310" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

Closed by PR #153 
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 40. TIU ..YANG `@shengyang2010` (**4** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/13#discussion_r4357678123" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Great update and elaboration on the developer guide!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/25#discussion_r4357709481" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Thank you for fixing the bug! It works now
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/59#discussion_r4449057066" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good use of switch-case statements
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/63#discussion_r4450412926" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Solid diagram! Like how u elaborated on the representation of arrows.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/17#issuecomment-6336422200" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

Well done
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/13#issuecomment-6336436658" expanded>
<div slot="header">

**6 :octicon-comment:** %%(other comment)%%
</div>

well done. keep it up
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 41. GABR..SOON `@GabrielYuSP` (**4** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/91#discussion_r4371510879" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how the grammar reuses `POSITIVE_INT_TOKEN` here instead of duplicating the numeric validation rules. This keeps zero, signs, and leading-zero values consistently rejected while leaving task-state validation to the service layer.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/91#discussion_r4371512091" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like the breadth of the parser coverage here. Testing spacing, integer boundaries, overflow, signs, leading zeroes, Unicode digits, reordered fields, and trailing input gives good confidence that the command grammar is both strict and predictable.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/91#discussion_r4371514871" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like how this keeps the reopening flow transactional: the candidate is validated first, the response is prepared, and `saveAndCommit` is responsible for publishing the state only after persistence succeeds. This makes the save-failure rollback behavior clear and consistent with the existing mutation commands.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/91#discussion_r4371516404" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

I like that this test checks more than just the remaining-minute value. Covering stored order, priorities, deadlines, occurrence provenance, settings, and exhausted counters helps ensure reopening changes only the intended task field.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/31#issuecomment-6150987857" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

This PR improves the robustness and documentation of the storage layer in a focused and consistent way: it adds defensive checks, clearer Javadoc, assertions, fine-grained logging, and broader regression coverage while preserving the existing file format and user-visible behavior. The changes appear aligned with the project goals and the verification evidence provided is substantial.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/69#issuecomment-6318445167" expanded>
<div slot="header">

**6 :octicon-comment:** %%(other comment)%%
</div>

@ka-how I added the printing part for this to test it but I can remove it and remerge if uw
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/70#issuecomment-6330838710" expanded>
<div slot="header">

**7 :octicon-comment:** %%(other comment)%%
</div>

Approved — this PR clearly improves commitment validation and conflict reporting while preserving the existing immutable snapshot and ID-counter behavior.

The implementation reports multiple conflicts in the documented order, retains the existing single-conflict wording, adds precise validation messages, and includes strong regression, UI, and release-test coverage. The documentation and test scenarios are also updated consistently.

I did not find any blocking issues. The reported Gradle, Checkstyle, JUnit, UI, release, and diff checks provide good confidence that this is ready to merge.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/71#issuecomment-6330866764" expanded>
<div slot="header">

**8 :octicon-comment:** %%(other comment)%%
</div>

Approved — this implementation cleanly adds partial commitment editing while preserving stable IDs, stored order, counters, and rollback behavior. The save-before-publish flow, overlap validation, plan invalidation, documentation, and comprehensive regression/UI coverage all look good. PR #70 is now merged, so the stated dependency is resolved.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/79#issuecomment-6362652610" expanded>
<div slot="header">

**9 :octicon-comment:** %%(other comment)%%
</div>

LGTM!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/issues/58#issuecomment-6362675955" expanded>
<div slot="header">

**10 :octicon-comment:** %%(other comment)%%
</div>

Already mostly implemented, printing could be overhauled to be clearer
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/80#issuecomment-6362682349" expanded>
<div slot="header">

**11 :octicon-comment:** %%(other comment)%%
</div>

lgtm
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/pull/93#issuecomment-6409669847" expanded>
<div slot="header">

**12 :octicon-comment:** %%(other comment)%%
</div>

LGTM!
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 42. YANG..CHEN `@zechby` (**4** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/87#discussion_r4404443872" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

maybe put your full name here like in AboutUs?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/87#discussion_r4404450528" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

overview says gradle build infra but i dont see it anywhere in the summary, maybe add a bullet for it or drop it
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/87#discussion_r4404455744" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

dont forget to fill this in after PE-D (or just remove it). might also be worth checking the page count once its a pdf
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/87#discussion_r4404460262" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

think this link is broken, AboutUs is already in docs/ so it should be team/angbryan.md like youjie's
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 43. TRAN..HIEN `@ducthien-k24` (**4** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/9#discussion_r4257003917" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

**issue (blocking)**: split now falls through to budget

case "split": only has a comment, so it falls through to case "budget": and returns the budget parser:

split d/Dinner a/90 n/3
Error: Please specify a budget command: 'budget set' or 'budget status'.

Fix: give split its own throw:

suggestion
        case "split":
            // TODO: D - return SplitCommandParser.parse(args);
            throw new TripJioException("This command is not available yet.");

PR #8 is merged, so this file will conflict with master. Please keep this throw when resolving the conflict.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/10#discussion_r4258558749" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

**issue (blocking):** Merge conflict with master

PR #8 and #9 have been merged, so this file conflicts with master. After resolving, it should be:

case "split":
    return SplitCommandParser.parse(args);
case "budget":
    return BudgetCommandParser.parse(args);
case "trip":
    return TripCommandParser.parse(args);
case "stats":
    return StatsCommandParser.parse(args);

The `throw "This command is not available yet."` line is no longer needed, since every case now returns.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/10#discussion_r4258565589" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

**issue:** `split list m/MONTH` ignores the month

The UG supports `split list [m/MONTH]`, but `m/` is never read here, so `split list m/09-2026` still shows October expenses.

Suggestion: parse the month here and pass it to `SplitListCommand` (null = no filter), then skip expenses from other months in `execute()`:

if ("list".equals(p.getPreamble())) ``{``
    String monthText = p.getOptional("m");
    YearMonth month = (monthText == null) ? null : DateUtil.parseMonth(monthText);
    return new SplitListCommand(month);
``}``
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/10#discussion_r4258572525" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

**issue:** Wrong error message for invalid `n/`

`split d/X a/10 n/abc` shows `Index must be a positive whole number.`, but the user did not enter an index.

'''suggestion
        int people;
        try ``{``
            people = Integer.parseInt(p.getRequired("n"));
        ``}`` catch (NumberFormatException e) ``{``
            throw new TripJioException("Number of people must be a whole number from 2 to 50.");
        ``}``
'''
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/15#issuecomment-6443341614" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

**issue (blocking):** Split data is lost on save/load.

`SplitExpense` no longer overrides `toStorageString`/`fromStorageString`, so:
- a new split is saved as `E|Dinner|30.00|...` (bill and people lost)
- existing `S|` lines are rejected and deleted on the next save

To reproduce:
split d/Dinner a/90 n/3
exit
→ data file has `E|Dinner|30.00|...`, and after restarting, `split list` is empty.

Also:
- `owe`/`settle` are not added to `Parser`, so they give "Unknown command"
- `p/`, `paid/`, `rate/` are missing from the prefix regex in `ArgumentParser`
- after merging latest master, `StorageTest` no longer compiles (new constructor)

Suggested fix: keep the old `S|` format and add the new fields (payer, participants,
currency, rate) at the end, so old data files still load. Please restore the split
round-trip test, and merge the latest master before re-requesting review.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/15#issuecomment-6443351566" expanded>
<div slot="header">

**6 :octicon-comment:** %%(other comment)%%
</div>

**suggestion (non-blocking):** A few smaller things to fix while you're in there.

- `SplitExpense` lost its old checks: `setAmount` no longer rejects a share below $0.01
  or a new bill smaller than your custom share, so `edit 1 a/...` on a split accepts anything.
- The class and method Javadoc in `SplitExpense` were removed; please add them back
  (and add Javadoc for `OweCommand`, `SettleCommand`, `Settlement`).
- `[owe]` lines are saved with `s.getAmount()` directly, e.g. `alice|33.333333`.
  Use `MoneyUtil.toStorageString(...)` like the other sections.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/15#issuecomment-6445530049" expanded>
<div slot="header">

**7 :octicon-comment:** %%(other comment)%%
</div>

**praise:** Thanks for the fixes! Split save/load, old `S|` files, `owe`/`settle`,
the new prefixes and the edit checks all work now.

**suggestion (non-blocking):** A few small things for a follow-up PR:

- `owe` lists people in a random order because it uses a `HashSet`
  (I got bob before alice, then the other way round). Please use a `TreeSet`
  or `LinkedHashSet`, otherwise text-ui-test output will not be stable.
- `owe` formats money with `String.format("%.2f")`, so large amounts show as
  `$1234.50`. Please use `MoneyUtil.format(...)` like the other commands.
- `SplitExpense` (model) imports `ArgumentParser` (parser). This goes against
  our `Parser → Command → Model` direction. Consider moving `parseDescription`
  to a util class, or validating the description inside the model.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/15#issuecomment-6446771478" expanded>
<div slot="header">

**8 :octicon-comment:** %%(other comment)%%
</div>

**issue (blocking):** `split` no longer triggers the budget warning.

`SplitCommand.getAffectedMonth()` was removed (and its test in `SplitCommandTest`),
so the main loop never checks the budget after a split.

To reproduce:
budget set a/100 m/10-2026
split d/Dinner a/270 n/3 dt/20-10-2026
→ share is $90 (90%) but no warning appears. On master it does.

Please restore the override (`return YearMonth.from(date);`) and the test.

**question (non-blocking):** After `settle`, deleting the split keeps the payment in
the ledger, so `owe` then shows "You owe alice". I think this is reasonable, but
could you mention it in the UG?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/23#issuecomment-6449818510" expanded>
<div slot="header">

**9 :octicon-comment:** %%(other comment)%%
</div>

This PR now conflicts with master in docs/[UserGuide.md](https://userguide.md/) because [#15](tg://search_hashtag?hashtag=15) was merged after this branch was created. Please run git pull upstream master, resolve the conflicts in [UserGuide.md](https://userguide.md/) (keep the current structure from master and move your new text into it), then push again.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/27#issuecomment-6459351431" expanded>
<div slot="header">

**10 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #7.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/28#issuecomment-6459352888" expanded>
<div slot="header">

**11 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #7.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/29#issuecomment-6459354269" expanded>
<div slot="header">

**12 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #9.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/30#issuecomment-6459355683" expanded>
<div slot="header">

**13 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #8.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/31#issuecomment-6459357223" expanded>
<div slot="header">

**14 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #10.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/32#issuecomment-6459358604" expanded>
<div slot="header">

**15 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #11.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/33#issuecomment-6459360003" expanded>
<div slot="header">

**16 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #13.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/34#issuecomment-6459361538" expanded>
<div slot="header">

**17 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #14.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/35#issuecomment-6459363322" expanded>
<div slot="header">

**18 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #14.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/36#issuecomment-6459364919" expanded>
<div slot="header">

**19 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #12.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/37#issuecomment-6459366412" expanded>
<div slot="header">

**20 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #16.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/38#issuecomment-6459368000" expanded>
<div slot="header">

**21 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #15.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/39#issuecomment-6459369467" expanded>
<div slot="header">

**22 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #18.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/40#issuecomment-6459370724" expanded>
<div slot="header">

**23 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #19.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/41#issuecomment-6459372111" expanded>
<div slot="header">

**24 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #21.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/42#issuecomment-6459373472" expanded>
<div slot="header">

**25 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #23.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/issues/43#issuecomment-6459375150" expanded>
<div slot="header">

**26 :octicon-comment:** %%(other comment)%%
</div>

Done in PR #25.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/20#issuecomment-6467441226" expanded>
<div slot="header">

**27 :octicon-comment:** %%(other comment)%%
</div>

**issue (blocking):** This PR now conflicts with master in 2 files (TripJio.java and docs/UserGuide.md) because the logging PR (#56) and the UG changes were merged after this branch was created. Please run git pull upstream master on forecast-feature, resolve, run ./gradlew check, then push:
1. TripJio.java (imports): keep both sides: IOException, Files, Path from master, and your LocalDate. Also check the main loop keeps master's assert command != null and logger.fine(...) lines, with your showTripBudgetWarning(command.getAffectedDate()); after showBudgetWarning(...).
2. docs/UserGuide.md, table of contents: merge both:
- Split expenses: split, split list, owe, settle (from master)
- Monthly budget: add your forecast
-  Trips: add your trip budget, trip summary

3. docs/UserGuide.md, before "Selected-trip filtering": keep your new trip budget and trip summary sections, and keep the &lt;!-- @@author teetoozs --> line directly above ### Selected-trip filtering. Without it, Titus's section is attributed to the wrong author and the closing &lt;!-- @@author --> below becomes unmatched.

 I tried the merge locally with these resolutions: all 274 tests pass, and trip warnings, trip summary, forecast and trip budget persistence all worked correctly in the app.

**suggestion (non-blocking)**: Please add Fixes #44, Fixes #45 and Fixes #46 to the PR description so the issues close automatically on merge.

**suggestion (non-blocking)**: A trip line in the data file with a 3-decimal budget (e.g. T|Japan|01-10-2026|05-10-2026|1.234) is loaded and silently rounded to $1.23, while trip budget a/1.234 is rejected. Consider validating the saved budget with the same rule (at most 2 decimal places) and skipping the line with a warning.

praise: Thanks for adding the getAffectedDate() hook. It fits nicely next to getAffectedMonth() in the main loop.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/57#issuecomment-6491685027" expanded>
<div slot="header">

**28 :octicon-comment:** %%(other comment)%%
</div>

**issue (blocking)**: This PR now conflicts with master in docs/diagrams/ExportClassDiagram.puml and docs/images/ExportClassDiagram.svg, because #60 (export) was merged after your branch was created. Please run git pull upstream master, then in the .puml keep both sides: your hide circle, !pragma layout smetana and > label arrows, and master's title Classes involved in export (no [Proposed]), HEADER: List&lt;String> and toCsvLines(allExpenses, selected). Then regenerate ExportClassDiagram.svg and push.

**suggestion (non-blocking)**: The title mentions issue 44, but that is Jeanette's trip budget issue (already closed by #20). Could you change it and add Fixes #26 and Fixes #54 to the description? I'd leave #48 open until everyone has filled in their PPP page.

**praise**: Thanks for working through all the DG review comments and for the shared SpendingTable. All 308 tests pass and the new stats tables look consistent with stats compare.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/59#issuecomment-6491836635" expanded>
<div slot="header">

**29 :octicon-comment:** %%(other comment)%%
</div>

**issue (blocking)**: This PR now conflicts with master in docs/AboutUs.md and docs/team/johnalday10.md, because #57 (Titus) fixed the About Us table and added starter PPP pages. Please run git pull upstream master and:
- AboutUs.md: keep master's version. It already has the correct team/johnalday10.md link and your photo for every member.
- docs/team/johnalday10.md: keep your version with the real contribution list.

**issue (blocking)**: After merging master, TextUiTest fails. #57 changed stats trip/ to the aligned table format, so lines 53–61 of text-ui-test/EXPECTED.TXT still contain the old Food: $30.00 … TOTAL SPENT: $55.00 block. Please regenerate the fixture from the merged build (run the jar with input.txt as described in text-ui-test/README.md), check that the only change is that table, then run ./gradlew check. I tried this locally: with the updated fixture, all 309 tests pass.

 praise: Nice regression test. It uses the packaged jar, a disposable folder, fixed year-2000 dates and a second JVM for the restart check, so it is deterministic and catches exactly this kind of output change.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/74#issuecomment-6578632228" expanded>
<div slot="header">

**30 :octicon-comment:** %%(other comment)%%
</div>

Thanks Titus, LGTM. I merged this onto the latest `master` (including #72) and checked it locally before merging.

**Build:** `./gradlew clean check` passes with 317 tests (5 new), plus Checkstyle and the text-ui-test.

**Manual tests on the built JAR:**
- **Save failure on `exit`** (data file made read-only):
  - `exit` now reports `Not exiting: data could not be saved...` and no longer claims the data was saved.
  - After fixing the permission in the same session, retrying `exit` saves and quits, and the data is kept.
  - Save failure at end of input now prints `Input ended. Exiting without saving...` and terminates once. Before, the v2.1 JAR printed about 180k lines in 2 seconds.
- **CSV:**
  - `=1+1`, `+SUM(A1)`, `-5 discount` and `@cmd` are exported with a leading `'`.
  - `=SUM(1,2)` becomes `"'=SUM(1,2)"`, so RFC 4180 quoting still applies.
  - Normal descriptions, amounts and ISO dates are unchanged.
  - The stored description inside TripJio stays `=1+1`.
- **Case-insensitive `split list`:** `SPLIT LIST`, `split LiSt` and `Split List m/11-2026` work, and `split LIST x` is still rejected.
- **No regressions:** replayed my 3 earlier release-test sessions (~190 commands). The output is identical to the submitted v2.1 JAR.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 44. EETH.. JIE `@Eethanzyj` (**3** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-1/tp/pull/8#discussion_r4260410267" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The User Guide specifies view ORDER_ID, e.g. view O001. Could we find orders by their stable ID instead of list position:)
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-1/tp/pull/8#discussion_r4260418962" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Could we align this output with the User Guide by showing the Order ID, customer details, due date, size, flavour, and filling pleaseeeee? Price and quantity are not currently documented in the guide.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-1/tp/pull/19#discussion_r4389251588" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Editing an order’s phone number can reassign Customer IDs, making `customer C002` show a different person. Could you keep IDs stable and add a regression test?
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 45. ANG ..RYAN `@AngBryan` (**2** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/48#discussion_r4266925105" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Looks clear and understandable
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/66#discussion_r4339385993" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Hardcoded for now. Not sure if there is a way we can make it dynamic 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-1/tp/pull/64#issuecomment-6321674148" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

RESOLVED

I am not sure what is the intended effect may need to double check.

In parser.java, pr suggested to use splitIntoPrefixValuePairs but this method is nowhere to be found
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 46. PANG..HERN `@Pang2004` (**2** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/90#discussion_r4373918211" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good practice validating every selected lesson and the total balance before updating any payment amounts. This prevents an invalid later lesson or overpayment from leaving earlier lessons partially updated.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/90#discussion_r4373918217" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Good fix using the remaining balance for both selection and summation. The new regression test checks the user-visible `next` output after a partial payment, which directly protects against the earlier bug.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/68#issuecomment-6029396953" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

LGTM!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/90#issuecomment-6408181551" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/92#issuecomment-6408359189" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

LGTM!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/106#issuecomment-6487502378" expanded>
<div slot="header">

**6 :octicon-comment:** %%(other comment)%%
</div>

LGTM!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/52#issuecomment-6555256771" expanded>
<div slot="header">

**7 :octicon-comment:** %%(other comment)%%
</div>

Already done in commit #87 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/35#issuecomment-6555305103" expanded>
<div slot="header">

**8 :octicon-comment:** %%(other comment)%%
</div>

commit 7d72c97 already added lesson fee editing 
commit 3ccf18f, PR #93  had done payment fixes, that made 0 dollar edge case lessons consistent in overall fee recording and preserved actual payments when fees changed
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 47. CHUA..GHAO `@jinghaochua` (**2** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-2/tp/pull/68#discussion_r4440549627" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Consider standardizing the error message format to match the project's usual Usage: COMMAND convention.

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-2/tp/pull/68#discussion_r4440562217" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Clarify if requireNoArguments() handles trailing/leading whitespace (e.g., .trim()) before triggering the error.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 48. EUGE..QUEK `@Eugene3129` (**2** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/25#discussion_r4221989098" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Should put MemberArgumentIds.NAME in a new line
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/59#discussion_r4390266569" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Numbering should be corrected
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4338401584" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Forgot to consider ClubFlowException, found a way to include it now
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4347050869" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Done, separated the parsing and fallback logic from the event construction
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-2/tp/pull/46#discussion_r4347072346" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Done, included a new ui.print overload method to add indentation automatically
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 49. VIVE..AVAN `@double-Vgun` (**1** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-3/tp/pull/3#discussion_r4141179239" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Please dont delete Lim Zi Jing
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 50. LAW .. YIN `@cheuk-yin` (**1** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/21#discussion_r4260172981" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

good use of logging for debugging
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 51. LAU .. WEN `@zzzwun` (**1** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-4/tp/pull/28#discussion_r4270835021" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

new function looks good to me, safe to merge 👍 
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 52. NATH..QUAN `@NUS-Nbnq` (**1** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/22#discussion_r4260643910" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

For this section should assert be used instead of a handled exception?  LTGM functionality wise
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/60#issuecomment-6501097504" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

Mac Runners seem to be dying on GH's side, DG changes are minor so should have no issue. Bypassing the Mac OS check and merging
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/59#issuecomment-6501131799" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

Mac Runners seem to be dying on GH's side. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-3/tp/pull/70#issuecomment-6595860256" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

Githubs' runners appear to be down again, bypassing since the commits are only to docs so they're safe.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 53. NAZA..VICH `@nabijonzzz` (**1** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/17#discussion_r4245069058" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

Our UG says extra parameters for commands like help, balance and exit are ignored (help 123 is interpreted as help), but here it throws an error. Since a mismatch between UG and behaviour would count as a bug in PE, could we just ignore the arguments here and update parse_helpWithArguments_throwsException accordingly?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/17#issuecomment-6137336261" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

Hi Ian, just a reminder since the v1.0 milestone is due today:

help 123 still throws an error, but our UG says extra parameters are ignored (it should behave like help).
recent and delete are now merged, so could you add them to the help table?

Once these are in, can be approved
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/87#issuecomment-6513480575" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

Looks great, clear structure and all 22 links work. Approving. Small thing: in docs/AboutUs.md your portfolio link is docs/team/chancheese.md, which is broken since AboutUs is already inside docs/. It should be team/chancheese.md (I had the same issue with mine). Maybe also mention categories/allowance in the Overview, since it currently lists only the v1.0 features.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 54. GAND..ANAV `@ProNoob116` (**1** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-4/tp/pull/27#discussion_r4269694034" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** (commented on others PR)
</div>

The assertions and logs here look great! Just needs a quick conflict resolution with the new master branch.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 55. LOU ..U YU `@lukelouyu` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-4/tp/pull/11#issuecomment-6075041154" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

I noticed that the AddCommand implementation is not yet integrated into the application's command-processing flow.

Specifically:
1. `Parser.java` does not dispatch the `add` command.
2. `AddCommandParser.java` still needs to handle argument parsing and validation.
3. `AddCommand.execute()` currently returns a success message but does not insert an Activity into ActivityList.
4. `AddCommand.java` should be placed under `command/activity/` according to our agreed project structure.

Could you complete the core Add functionality and coordinate the shared Parser.java integration with the team before we merge? And make sure do one or two test. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-4/tp/pull/11#issuecomment-6075993345" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

approved to merge 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-4/tp/issues/34#issuecomment-6319456361" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

Uploaded the DP Template
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-4/tp/pull/58#issuecomment-6489805196" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

the current one got some error (the A and C circle), please follow the latest branch, thanks. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-4/tp/pull/57#issuecomment-6489808904" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

the current one got some error (the A and C circle), please follow the latest branch, thanks.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-4/tp/issues/66#issuecomment-6539335109" expanded>
<div slot="header">

**6 :octicon-comment:** %%(other comment)%%
</div>

resolved
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 56. KIM ..YEON `@doyk0215` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/42#issuecomment-6162338703" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

Nice use of assertions
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/52#issuecomment-6172873664" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

Superseded by #58, which resolves the conflicts with develop and passes the GitHub CI checks.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/60#issuecomment-6309204454" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

LGTM!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/94#issuecomment-6313869679" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/96#issuecomment-6314740422" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

Follow-up required: harden ApplicationSnapshot decoding to reject unknown properties. Add a regression test showing that an unrecognized format-2 field is rejected rather than silently dropped on re-serialization, and keep the unsupported-field documentation accurate. This follow-up is not included in this PR.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/118#issuecomment-6356020202" expanded>
<div slot="header">

**6 :octicon-comment:** %%(other comment)%%
</div>

Assertion well used, clean and readable code.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/124#issuecomment-6382459099" expanded>
<div slot="header">

**7 :octicon-comment:** %%(other comment)%%
</div>

**[P2] Update the correction-command limitations and help coverage**

The User Guide says there is no command to reverse an erroneous loan or return, and the Developer Guide says correction commands are not implemented. However, this PR documents and implements `reverse-loan` and `reverse-return` (including help text). Please remove those outdated limitation claims. Also add both commands to the smoke test’s `commands` tuple: it currently omits them while the guides say all command-help entries are exercised.

References: [User Guide lines 581–582](https://github.com/AY2627S1-CS2113-W13-3/tp/blob/0031b22dc6c93ed889f81806de5bcb7a9be22822/docs/UserGuide.md#L581-L582), [Developer Guide lines 1319–1320](https://github.com/AY2627S1-CS2113-W13-3/tp/blob/0031b22dc6c93ed889f81806de5bcb7a9be22822/docs/DeveloperGuide.md#L1319-L1320), [smoke test lines 45–55](https://github.com/AY2627S1-CS2113-W13-3/tp/blob/0031b22dc6c93ed889f81806de5bcb7a9be22822/test/run-cli-smoke-tests.py#L45-L55), [help implementation](https://github.com/AY2627S1-CS2113-W13-3/tp/blob/0031b22dc6c93ed889f81806de5bcb7a9be22822/src/main/java/lablog/HelpCommands.java#L74-L101).
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/125#issuecomment-6382984567" expanded>
<div slot="header">

**8 :octicon-comment:** %%(other comment)%%
</div>

**Small coverage follow-up:** The new `why-unavailable` command has integration coverage in `UnavailableReasonCommandsTest`, but it is not included in the command-name tuple in `test/run-cli-smoke-tests.py` that checks help through the packaged JAR. Please add it there so the packaged help check covers the new command as well.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/124#issuecomment-6383181979" expanded>
<div slot="header">

**9 :octicon-comment:** %%(other comment)%%
</div>

Issues resolved, no need for follow up.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/126#issuecomment-6393163997" expanded>
<div slot="header">

**10 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/131#issuecomment-6436293550" expanded>
<div slot="header">

**11 :octicon-comment:** %%(other comment)%%
</div>

Nice cleanup, all looking good
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 57. SEOW..NARD `@ranoot` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/2#issuecomment-5903994096" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/36#issuecomment-6015860342" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

Both halves of this story are on `master`: editing a student (F1.5, `edit STUDENT_ID`, merged in #60) and editing a lesson (F2.4, `edit LESSON_ID`, merged in #67). Closing as completed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/37#issuecomment-6015861119" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

Both halves of this story are on `master`: deleting a student (F1.6, `delete STUDENT_ID`, merged in #60) and deleting a lesson (F2.5, `delete LESSON_ID`, merged in #67). Closing as completed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/16#issuecomment-6015861952" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

Both features this story depends on are on `master`: `record` saves the notes against a lesson (F2.3, merged in #67), and `view` shows them under each lesson, newest first (F1.3, merged in #60). Closing as completed.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/54#issuecomment-6015862760" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

All five lesson features (F2.1 to F2.5) were merged in #67, and every story they satisfy (#10, #14, #16, #21, #22, #36, #37) is now closed. Closing the epic.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/23#issuecomment-6030729353" expanded>
<div slot="header">

**6 :octicon-comment:** %%(other comment)%%
</div>

Delivered by the `assign` command (F3.1) in #61. Checked on master: `assign S1 Worksheet 3B d/05-10-2026` creates the homework with its own ID and due date, and rejects an unknown student, an invalid date or a missing description.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/24#issuecomment-6030729849" expanded>
<div slot="header">

**7 :octicon-comment:** %%(other comment)%%
</div>

Delivered by the `submit` command (F3.2) in #61. Checked on master: a submitted item drops out of `homework` and `view`, and submitting it twice or using an unknown ID gives an error.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/17#issuecomment-6030730318" expanded>
<div slot="header">

**8 :octicon-comment:** %%(other comment)%%
</div>

Both halves are on master: `homework [STUDENT_ID]` (F3.3, #61) lists outstanding items soonest first and marks overdue ones, and `view` (F1.3, #60) shows the student's outstanding homework.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/7#issuecomment-6030730761" expanded>
<div slot="header">

**9 :octicon-comment:** %%(other comment)%%
</div>

Delivered by the `help` command (F6.1) in #62. Checked on master: it lists every command with its format and one example, and ignores extra words. It already lists `save` and `reload`, which arrive with F5 (#48, #49).
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/55#issuecomment-6030732517" expanded>
<div slot="header">

**10 :octicon-comment:** %%(other comment)%%
</div>

All three stories (#23, #24, #17) are closed and F3.1 to F3.3 are on master.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/58#issuecomment-6030733016" expanded>
<div slot="header">

**11 :octicon-comment:** %%(other comment)%%
</div>

Its one story (#7) is closed and F6.1 is on master.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/41#issuecomment-6558374244" expanded>
<div slot="header">

**12 :octicon-comment:** %%(other comment)%%
</div>

The feature has the potential to cause a large number of bugs and will not be implemented.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/127#issuecomment-6576891249" expanded>
<div slot="header">

**13 :octicon-comment:** %%(other comment)%%
</div>

Thanks for the review. Writing those tests turned up a real bug, so I fixed it in 8430cf3:

- **Bug:** a name in capitals swallowed a subject after it. `add n/RAVI S/O Level Math l/Sec 4 p/91234567` saved the name "RAVI S/O Level Math" with no subject, and `n/RAVI S/O KUMAR s/O Level Math` lost its subject the same way. An `S/O` after a name in capitals now stays in the name only if the name is still in capitals after it, so `RAVI S/O KUMAR` is kept whole and "O Level Math" becomes a subject again.
- **Tests you asked for** (`ArgumentParserTest` and `StudentCommandsTest`):
  - **Names ending with `s/o` / `d/o`:** in any case, at the end of the command or right before another prefix. `add` and `edit` reject these with the name error and change nothing, instead of quietly saving a subject called "O".
  - **Mixed case:** `S/o`, `D/o` and `s/O` after mixed-case names, and the capitals cases above.
  - **Allowed prefixes nearby:** the name in the middle of the command, chained `d/o … s/o … s/Math`, `s/oKumar` with no space, and `d/o` when the command also has a `d/` prefix.

Only the two capitals tests failed before the fix; the rest pin the current behaviour. 416 tests pass. One known ambiguity remains and is documented in the UG: `n/Ravi s/O Kumar` (mixed case, capital O) reads as Ravi with the subject "O Kumar", which the result's `Subjects:` line shows.

</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 58. CHIA..ITUS `@teetoozs` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/7#issuecomment-6029964737" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

yay 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/57#issuecomment-6491462977" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

Guys i changed the DG after profs feedback but im not sure about the reference formatting in S/N 1.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/57#issuecomment-6491718435" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

yups all dones
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 59. AMIR..FAIZ `@Chomus-ai` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/90#discussion_r4373834814" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Issues have been resolved under new commit.

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/64#issuecomment-6029710424" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

Noted for future commits. Offending commits have been removed from main branch.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/34#issuecomment-6257870087" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

Has been completed under commit a47585d.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/issues/33#issuecomment-6398881014" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

Completed and merged under commit 07a06e2
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 60. SHEN..CONG `@yuncongshen` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/issues/38#issuecomment-6309189570" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

Well done Zeph!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/issues/40#issuecomment-6309199824" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

Looking good Doyeon!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/95#issuecomment-6313155974" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

Looks good! Remember to update the command hints and Javadoc 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/122#issuecomment-6362308091" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

Reviewed the correction workflow, dependency checks, availability handling, and persistence. Original audit evidence is retained, invalid corrections are validated before state changes, and reversed loans are restored correctly across reloads.

Independently ran Java 25 checks: all 274 tests and both Checkstyle tasks passed. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/126#issuecomment-6384148577" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

Merge conflicts resolved
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/140#issuecomment-6498056044" expanded>
<div slot="header">

**6 :octicon-comment:** %%(other comment)%%
</div>

LGTM
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 61. ZEPH..NKAI `@zephtzk` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/59#issuecomment-6309180792" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

approved
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 62. KOH ..G DE `@Yong-De` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/9#issuecomment-6339248436" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

Live timer UI is a bit bugged :(
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/13#issuecomment-6339256259" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

It works now!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/15#issuecomment-6339266636" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

Nice it passes `./gradlew check` now
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/33#issuecomment-6406920815" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

This is good. For combat I think a couple more skills mixed in would be good. Besides combat, could you come up with some prompts for events as well? I was thinking events could be conversations where you type out the reply. I was also thinking it would be good to have some short phrases (Like 1-3 words) in the prompt bank for little mini games. Idk if you want to work on this but maybe a good idea to create a CSV to read from?
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/62#issuecomment-6593484449" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

Looks good!
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 63. LIM .. WEI `@Lim-Yu-Wei` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/112#discussion_r4431534840" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Fixed in 532926e: added Lesson --> Data : lesson with an activation bar on lesson:Lesson.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/113#discussion_r4434966068" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Good point, removed it. I’ll add it back with a PR link if it gets merged before the deadline.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/113#discussion_r4434966404" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Removed for now since there’s no merged PR yet. I’ll add it back with a link if the DG PR gets merged in time.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/113#discussion_r4434967024" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Removed the TODO.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/113#discussion_r4434967253" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

That’s Amir’s row, not mine. His PR [AY2627S1-CS2113-W12-2/tp#114](https://github.com/AY2627S1-CS2113-W12-2/tp/pull/114) fixes it. My own link on line 9 is fixed in this PR.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-2/tp/pull/79#issuecomment-6282051054" expanded>
<div slot="header">

**6 :octicon-comment:** %%(other comment)%%
</div>

Built the merged branch locally (with #80 merged in). Tests and checkstyle pass.

I agree with @ong04 on fee_statement. Looking at PaymentCommands.feeStatement, it lists every lesson with no isCancelled() check, so a cancelled lesson shows as $60.00 unpaid. The simplest fix is to add (cancelled: REASON) after the row, the same marker lessons uses.

On point 2: I’ve got a follow-up fix for filter ready. Cancelled lessons now show (cancelled: REASON) and aren’t counted in “Total fees”. I’ll open a PR once this merges. The HelpCommand/UserGuide conflicts with #80 are already resolved.

Will approve once fee_statement is fixed.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 64. LEE .. TZE `@YamYamui` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/97#issuecomment-6345243007" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

The import path validates a detached snapshot and writes it before replacing the shared books, which preserves existing command references and avoids publishing a failed import. The explicit --replace syntax and legacy migration documentation make the behavior clear. Keep #98 next in the merge sequence for the additional input-envelope protections, and coordinate the schema with the structured-fault stack.

Review scope: source inspection and the validation reported in the PR description. I have not run the tests locally; GitHub exposed no check runs or commit-status results for the reviewed head.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/98#issuecomment-6345244215" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

The duplicate-key, size, encoding and unknown-field checks strengthen the import boundary. Deriving accepted fields from the serialized schema and rejecting unsupported properties avoids silently discarding data. The regression coverage addresses source/destination preservation. Merge #97 first; retain these protections when integrating the newer fault schemas. This PR is currently a draft.

Review scope: source inspection and the validation reported in the PR description. I have not run the tests locally; GitHub exposed no check runs or commit-status results for the reviewed head.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/99#issuecomment-6345245288" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

The history handler displays recalled input without dispatching it, so recall cannot accidentally repeat a mutation. The bounded in-memory list and explicit exclusions are straightforward, and the documentation explains session scope and contact-detail visibility. Merge #97 and #98 first. This PR is currently a draft.

Review scope: source inspection and the validation reported in the PR description. I have not run the tests locally; GitHub exposed no check runs or commit-status results for the reviewed head.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/100#issuecomment-6345246507" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

Sorting a copied inventory list preserves registration order, and the asset-ID tie-breakers make output deterministic. The supported-field validation is clear. GitHub currently reports merge conflicts: when resolving them, preserve the category/location/status filtering already merged in #101 and compose filtering with sorting. Re-run the integrated tests before merging.

Review scope: source inspection and the validation reported in the PR description. I have not run the tests locally; GitHub exposed no check runs or commit-status results for the reviewed head.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/106#issuecomment-6345247696" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

The batch-return implementation resolves and validates every selected loan before marking any returned, preventing partial updates for invalid selections or return dates. Duplicate IDs are rejected, and limiting faults/ to a single unit keeps the description unambiguous. The documentation distinguishes validation atomicity from the existing save-failure behavior.

Review scope: source inspection and the validation reported in the PR description. I have not run the tests locally; GitHub check runs for the reviewed head: build (windows-latest): completed/success; build (ubuntu-latest): completed/success; build (macos-latest): completed/success.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/107#issuecomment-6345248783" expanded>
<div slot="header">

**6 :octicon-comment:** %%(other comment)%%
</div>

Stable fault IDs and immutable records provide a clear basis for later severity and repair features. Keeping structured faults separate from derived history avoids duplicate reports, and persistence retains the identifiers. GitHub currently reports merge conflicts. Coordinate the format-3 changes with #97/#98 so import, export and live persistence share the fault schema, then re-run integration tests.

Review scope: source inspection and the validation reported in the PR description. I have not run the tests locally; GitHub check runs for the reviewed head: build (ubuntu-latest): completed/success; build (windows-latest): completed/success; build (macos-latest): completed/success.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/108#issuecomment-6345249911" expanded>
<div slot="header">

**7 :octicon-comment:** %%(other comment)%%
</div>

The shared FaultBook applies the severe-fault rule consistently to lending and availability displays while leaving active loans and returns valid. UNSPECIFIED preserves legacy records without inventing a severity assessment. Merge #107 first. GitHub currently reports merge conflicts; preserve the existing list filters and shared fault book when resolving them, then re-run integration tests.

Review scope: source inspection and the validation reported in the PR description. I have not run the tests locally; GitHub exposed no check runs or commit-status results for the reviewed head.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/109#issuecomment-6345251026" expanded>
<div slot="header">

**8 :octicon-comment:** %%(other comment)%%
</div>

Resolution replaces one immutable fault record while retaining the original report and adding a separate repair-history entry. The unresolved-severe query continues to block lending when another severe fault remains. Merge #107 and #108 first. GitHub currently reports merge conflicts; retain the newer persistence schema, existing equipment commands and import validation during integration, then re-run tests.

Review scope: source inspection and the validation reported in the PR description. I have not run the tests locally; GitHub check runs for the reviewed head: build (ubuntu-latest): completed/success; build (macos-latest): completed/success; build (windows-latest): completed/success.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-3/tp/pull/110#issuecomment-6345738275" expanded>
<div slot="header">

**9 :octicon-comment:** %%(other comment)%%
</div>

Integration verified on Java 25.0.4: all 154 tests pass, both Checkstyle checks pass, shadowJar builds, and all seven packaged CLI smoke tests pass. GitHub Windows and Ubuntu builds also pass. The macOS job remains queued without an assigned runner after an extended wait; it is not a passing check. Completing the normal merge on the unprotected develop branch while leaving that job intact. The merge preserves the original PR ancestry and all integrated features.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 65. HENG.. HEN `@lololol8484` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/110#discussion_r4439351187" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

I think this feels weird because allowance doesn't add the first month's allowance automatically. But the idea here is that user should be saving money so any drop below the opening balance would mean that the user has spent more than he has deposited since starting his account in which case a warning should be given for him to start watching his expenses. 

Let me know if this makes sense, we can discuss on what kind of behaviour we want here
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/110#discussion_r4442332909" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Added AlertCommand for this, thanks!
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/49#issuecomment-6411774020" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

Implemented proposed changes
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/79#issuecomment-6502162888" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

Resolved merge conflicts. 

Updated the category help text and User Guide to show category [NAME]. The guides now clarify that category add and category list create categories named “add” and “list”; they are not subcommands. Added tests for both names and corrected outdated parser comments.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-2/tp/pull/109#issuecomment-6569587435" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

Implemented proposed changes. Will handle merge conflicts in PR #110 
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 66. ERNE.. WEE `@ernestgoh-god` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/issues/40#issuecomment-6379743635" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

This issue can be closed after printing has been implemented @ka-how.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-1/tp/issues/40#issuecomment-6393851755" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

Issue can be closed.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 67. ALDA..EREZ `@johnalday10` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/7#issuecomment-6029960954" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

Looks good to me!
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 68. MUHA..AHIM `@officialasyrafrahim` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-4/tp/pull/25#issuecomment-6150007972" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

Update: reported failures are fixed. End date-time validation now compares the full date-time via an injected Clock, and the launcher is corrected (gradlew.bat restored to upstream, new gradlew.sh wrapper). Checked overlaps with PR #24, which is merged and already fixed the duplicate import. ./gradlew.sh check on Java 25: 360 tests passed, checkstyle and JaCoCo clean.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-4/tp/pull/25#issuecomment-6150154257" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

Upstream conflicts resolved by merging master (PR #24) and retaining its implementation. Launcher corrections applied (Windows .bat and original gradlew preserved, executable gradlew.sh added). 359 tests plus Checkstyle and coverage passed on Java 25.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-4/tp/pull/105#issuecomment-6576045171" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

Retracted at the author's request. The amended PPP is being kept as a markdown file.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 69. MAND..UMAR `@neil0618` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/139#discussion_r4444876870" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Good catch, it is a private static helper. Replaced the arrow with a note in set-targets.puml and regenerated set-targets.svg (&lt;hash>).
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 70. GANG..THAM `@GauthamNandi` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/134#discussion_r4443133397" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Yes. The code backs that up: ViewMealsCommand checks for an empty log first, so the date message only applies to a non-empty log.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/143#discussion_r4449479792" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

thanks for the feedback. I made the appropriate changes now
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/issues/39#issuecomment-6394579624" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

My Developer Guide page is up for review in PR #78: https://github.com/AY2627S1-CS2113-W13-4/tp/pull/78

Enhancement: recording meals eaten and tracking nutrition (`record-meal`, `view-meals`). The new section "Recording meals and tracking nutrition" covers purpose and scope, architecture, class-level design, parsing and execution, invalid input, and design rationale, with a class diagram and two sequence diagrams (Figures 11-13).

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/issues/64#issuecomment-6394579902" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

My User Guide update is up for review in PR #78: https://github.com/AY2627S1-CS2113-W13-4/tp/pull/78

It adds "Recording a Meal" and "Viewing Recorded Meals" sections, with the matching rows in Commands at a Glance, the workflow, troubleshooting, FAQ and the `help` list.

</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/pull/118#issuecomment-6555501492" expanded>
<div slot="header">

**5 :octicon-comment:** %%(other comment)%%
</div>

Should fix before merge

1. A blank feedback message can crash the app (CommandResult.java:261). The new CommandResult constructor throws an unchecked IllegalArgumentException on blank feedback. MishMash.executeCommand only catches MishMashException, so one blank message ends the session. Before this PR, a blank string was just printed. The default Command.executeWithResult checks for null but not blank, so it has the same problem.
2. sameIngredients changed behavior (PlannedMeal.java:188). It used to be an exact, ordered comparison. It is now order-insensitive, case-insensitive and whitespace-normalised. This causes two problems:
   - If a user runs customize-meal to change only the capitalisation or order of ingredients, the command says "Nothing was changed" and discards the edit.
   - The grocery list still matches names exactly, so Rice and rice give different grocery lines. The new comparison hides a change that does affect the generated list.
3. False warning in CustomizeMealCommand (line 106). With a category-restricted diet such as vegetarian, the "customized ingredient names are not classified" warning appears even when the user just restored the source recipe's ingredients. The output is then labelled [WARN] instead of [DONE]. The warning should depend on updatedMeal.hasCustomizedIngredients().
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 71. LEE ..STIN `@oilybikechain` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W13-4/tp/issues/20#issuecomment-6145404919" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

Closed in commit #21 
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 72. TRUO..HUNG `@vanitasluna` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/4#issuecomment-6336749919" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

you did it well !
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/10#issuecomment-6336760110" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

well done !
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/9#issuecomment-6336771374" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

nice !
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/55#issuecomment-6578109789" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

nice work!!
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 73. NGUY..KHOA `@Lmaokx` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/29#issuecomment-6411146831" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

Great work, although the same seed requires the same sequence of gameplay choices to reproduce a run, but we can just make the same choice.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-4/tp/pull/33#issuecomment-6411567775" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

All feature + Integrate seed gen
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 74. MADH..NNYA `@anannya-mk` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-1/tp/pull/8#discussion_r4262912928" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Done!! view now uses order IDs (view O001), and the output shows the order ID, customer, due date, size, flavour, filling and status. The user guide is updated to match. This builds on #11, so the diff includes its commits until #11 is merged.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W12-1/tp/pull/19#discussion_r4390568825" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Thanks! Fixed: the Customer ID is now assigned once when an order is added and saved with the order (9th field in the data file, old files still load), so editing a phone number no longer changes any ID. Added regression tests in CustomerListTest, CustomerIdStorageTest and CustomerHistoryCliTest. Also merged the latest master (find).
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 75. MIRA..FABE `@itsDoodlez` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/59#issuecomment-6514928118" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

looks good
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 76. TOH ..HEAN `@siewhean` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-2/tp/pull/1#issuecomment-5923581769" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

Updated AboutUs.md
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T10-2/tp/pull/21#issuecomment-6184237997" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

Assertion test is only for tutorial, not needed for the main code
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 77. LAM ..UCAS `@M4ttL4m` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-4/tp/issues/11#issuecomment-6073858205" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

Implement recursive flood fill logic in Board.java to handle cascading reveals of blank cells (0 adjacent mines) and add JUnit test cases in BoardTest.java.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 78. JEAN..XUAN `@jeanetteong` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/7#issuecomment-6029947301" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

looks good
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/8#issuecomment-6127315410" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

nice
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-1/tp/pull/20#issuecomment-6476725342" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

Thanks for the review!

1. Merged `upstream/master` into `forecast-feature` and resolved the conflicts in `TripJio.java` and `docs/UserGuide.md` as instructed.
2. Kept `&lt;!-- @@author teetoozs -->` right above `### Selected-trip filtering`.
3. Addressed the suggestion for 3-decimal budgets: `TripBook.loadStorageLine` now rejects budgets with more than 2 decimal places and skips the line with a warning (tested in `TripBudgetCommandTest`).
4. Added `Fixes #44, Fixes #45, Fixes #46` to the PR description.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 79. ZHEN..TING `@zackyesten` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-4/tp/pull/27#discussion_r4269715418" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

OK, now it resolved
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-4/tp/issues/5#issuecomment-6074500093" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

Completed in PR #6, which has been merged into master.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-4/tp/issues/12#issuecomment-6074505753" expanded>
<div slot="header">

**3 :octicon-comment:** %%(other comment)%%
</div>

Completed in PR #21, which has been merged into master.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-4/tp/pull/25#issuecomment-6166280055" expanded>
<div slot="header">

**4 :octicon-comment:** %%(other comment)%%
</div>

Thanks for fixing the Checkstyle issues — the latest CI is passing.

The null-cell assertion in floodFill() is useful because it catches a broken board invariant before the cell is accessed. Replacing the hard-coded mine count in the initialization log with MINES also keeps the message consistent with the configuration.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 80. LAM ..ERRY `@LCY-0976` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/17#discussion_r4227092578" expanded>
<div slot="header">

**1 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

This student class is used to represent the instance of user. Can change its class name if u want. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/17#discussion_r4227139213" expanded>
<div slot="header">

**2 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

I think we can have a UI class that responsible for showing option. Then , in the class , define a user instance to provide the service.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/17#discussion_r4227195147" expanded>
<div slot="header">

**3 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Public class UI``{``
Public static void interact``{``
//Can ask for name or some information we need first
Student user(....)
// if user want to add module 
Call user.addmodule (module)

I think can do like this 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#discussion_r4375550037" expanded>
<div slot="header">

**4 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Ok.fixed
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#discussion_r4375555975" expanded>
<div slot="header">

**5 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

OK. fixed
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#discussion_r4375569106" expanded>
<div slot="header">

**6 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

ok. fixed
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#discussion_r4375572660" expanded>
<div slot="header">

**7 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Ok.fixed
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#discussion_r4375577603" expanded>
<div slot="header">

**8 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Ok. fixed
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#discussion_r4375581386" expanded>
<div slot="header">

**9 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Ok.fixed
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/47#discussion_r4400193905" expanded>
<div slot="header">

**10 :octicon-git-pull-request::octicon-comment:** %%(commented on own PR)%%
</div>

Oh I just fixed it with "Objects.equals(module.getSemester(), semester)". Let me change it.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#issuecomment-6384623839" expanded>
<div slot="header">

**11 :octicon-comment:** %%(other comment)%%
</div>

there is some style problem in my original PR. Now fixed. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#issuecomment-6410124221" expanded>
<div slot="header">

**12 :octicon-comment:** %%(other comment)%%
</div>

> Thanks for taking this on and for explaining your thinking in the description. Writing the tests first and covering the invalid-input cases is good, the test names follow our featureUnderTest_scenario_expected format, and the round-up logic in estimateLetterGrade is correct at the boundaries.
> 
> Please address before merging:
> 
> 1. Student#targetGPA shouldn't print or return void. Return the result and let a TargetCommand build the Response (comment on L311).
> 2. The "Current GPA" line prints unformatted numbers (L319, L327).
> 3. Missing space before "(About ..." (L333 to 334).
> 
> On your question: yes, I'd remove the duplication by sharing the "counts toward GPA" rule between calculateGpa, calculateTotalCredits and a new calculateTotalGradePoints (details on L318 to 320).

I will try to combine the two function : calculateGpa and calculateTotalCredits
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/40#issuecomment-6412246591" expanded>
<div slot="header">

**13 :octicon-comment:** %%(other comment)%%
</div>

In this new commit, I fixed return type problem but it is a bit different. As the function TargetGpa has 3 kinds of output , i.e. 3 cases : already secure, normal, unreachable , if we want to let it return a correct output of each case, we will need a new data structure storing the status/case and its corresponding output. Then, let the function output this object. Or, we may need to check all the cases in the frontend (TargetGpaCommand) ,which is more messy I think. So, I let the backend function return the String message. TargetGpaCommand just parse and receive that string message. 

Secondly, I refactor the calculateGpa function. I construct a new datatype : GpaData , storing the total credits and total grade point, and a new function calculateGpaData which calculate total credits and total grade points (GpaData). Then , define calculateGpa function with the formula : gpa  = total grade points / total credits. This should improve the reusability of the code as I can reuse them in my TargetGpa function. Note that all test cases are passed. Your function still works perfectly. 

Thirdly, I added TargetGpaCommand and update the tests , include new tests for TargetGpaCommand and some refactored tests for TargetGpa. All tests are passed. 
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/issues/34#issuecomment-6464333413" expanded>
<div slot="header">

**14 :octicon-comment:** %%(other comment)%%
</div>

bro does not mention what is the command for showing unplanned modules.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/issues/44#issuecomment-6467476088" expanded>
<div slot="header">

**15 :octicon-comment:** %%(other comment)%%
</div>

<img width="666" height="454" alt="Image" src="https://github.com/user-attachments/assets/a429b4ed-033b-4abb-af24-a01beebae6a8" />
bro, what is the problem of add function? I did not see anything unexpected. Would you please describe the issue? It can be detected correctly in my environment.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/issues/44#issuecomment-6467625754" expanded>
<div slot="header">

**16 :octicon-comment:** %%(other comment)%%
</div>

OK
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/47#issuecomment-6468310253" expanded>
<div slot="header">

**17 :octicon-comment:** %%(other comment)%%
</div>

now it should be fine. I also added a test for it.
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-2/tp/pull/61#issuecomment-6516532945" expanded>
<div slot="header">

**18 :octicon-comment:** %%(other comment)%%
</div>

looks good, merge!
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 81. LI R..CHEL `@rachelnwk` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-T11-3/tp/issues/91#issuecomment-6595190992" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

#95 
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 82. RASM..ENTO `@WilliamKentoRasmussen` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-3/tp/issues/6#issuecomment-6052918720" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

Will be done thursday afternoon
</panel>

<panel  popup-url="https://github.com/AY2627S1-CS2113-W10-3/tp/pull/10#issuecomment-6053400729" expanded>
<div slot="header">

**2 :octicon-comment:** %%(other comment)%%
</div>

Problems with indentation grawdle check. Fix in later iterations. I will merge it now, so team members can work on their part.
</panel>

</panel>


<panel type="info"  collapsed>
<div slot="header">

### 83. DANG..THAM `@Pratham-tech` (**0** comments)
</div>


<panel  popup-url="https://github.com/AY2627S1-CS2113-W14-2/tp/pull/31#issuecomment-6166069621" expanded>
<div slot="header">

**1 :octicon-comment:** %%(other comment)%%
</div>

close #32 and #33
</panel>

</panel>
