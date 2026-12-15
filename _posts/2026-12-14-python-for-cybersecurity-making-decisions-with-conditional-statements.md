---
title: Python for Cybersecurity - Making Decisions with Conditional Statements
image:
  path: /assets/2026-12-14-python-for-cybersecurity-making-decisions-with-conditional-statements/rx8ixdrx8ixdrx8i.jpeg
date: 2026-12-14 06:00:00 -0600
categories: [Programming Languages, Python]
tags: [python, python-fundamentals]     # TAG names should always be lowercase
---

Cybersecurity is full of decisions: A security analyst decides whether an event requires investigation, a pentester determines if a vulnerability can be exploited, and IDS/IPS decides whether incoming network traffic is safe or malicious, a SIEM checks whether an event matches a detection rule, and a firewall decides whether to allow or block a connection. At its core, every layer of security is a decision.

In the [previous article](/posts/python-for-cybersecurity-evaluating-situations-with-boolean-expressions), you explored _Boolean expressions_ and learned how to use them to evaluate security events for suspicious login activity. But identifying suspicious login activity is only half the job. Your security tool must also decide what to do next: raise an alert?, notify the user?, display a summary of findings?, you name it!

This is where **conditional statements** come into play. They allow your program to decide what to do next based on a given situation. It's like giving your security tools the ability to make their own decisions. 

Throughout this lesson, we'll walk through a practical scenario, exploring the different ways Python lets you control the flow of your program. So, without further ado, let's jump right in!

## The Scenario

Your boss and the rest of your team are pleased with the detection rules you've developed to identify different types of suspicious login activity across your organization's Windows infrastructure.

However, your success has brought a new request. Your team wants to take things a step further and make your detection tool more actionable. After all, identifying suspicious activity is useful, but SOC analysts also need clear and relevant information to investigate security events and respond accordingly.

So, you come up with the following proposal: the tool should generate a structured notification that provides _relevant incident details_, assigns an _appropriate severity level_, and _recommends actions_ based on the type of activity detected.

Something like this:

![Desktop View](/assets/2026-12-14-python-for-cybersecurity-making-decisions-with-conditional-statements/20261213142549.png)

You present your proposal to your boss, who likes the idea and gives you green light 🚦to start implementing it. 

So, time to roll up your sleeves, fire up your favorite code editor, and get to work!

## The `if`  / `elif` / `else` Chain Decision

Here's where things get interesting. 

So far, your security tool can only store information, evaluate conditions, and determine whether something is `True` of `False`. 

Here's a quick reminder of what each security rule currently does: 

- `is_brute_force_attack` identifies a potential brute-force attack when a remote logon has failed repeatedly and the source IP address is unknown.
- `has_too_many_known_ip_logon_failures` flags failed remote logons from known IP addresses that have reached the predefined threshold.
- `is_logon_failure_from_unknown_source` spots remote logons coming from unknown source IP addresses.

But how do you make your tool actually act on those results?

Well, that's where these three little guys come into play: `if`, `elif`, and `else`. They're essentially the foundation of decision-making in Python, giving your programs the ability to choose what happens next.

### Making Your First Decision with the  `if` Statement

The `if` statement is really straightforward: **it execute a block of code only when a given condition is** `True`.

But, if the condition turns out to be `False`, Python will simply skip that block of code and continue executing the rest of your program.

Take a look at this example:

```python
if is_brute_force_attack:
    print("[CRITICAL] Potential Brute-Force Attack Detected!")
```

Here, the message will only be displayed if `is_brute_force_attack` is `True`. If it's `False`, Python will skip that block and move on to the next line of code.

Now, let's put this into practice with our security monitoring tool.

We're going to use this same logic to prepare the _Critical Notification_ containing the incident details and recommended actions for the analyst. Here's how we'll do it:

```python
if is_brute_force_attack:
    # critical notification
    severity_badge = "[CRITICAL]"
    alert_banner = "SECURITY ALERT"
    alert_summary = "Potential Brute-Force Attack Detected"
    incident_details = (
        f"Account:            {account_name}\n"
        f"Source IP:          {source_ip_address}\n"
        f"Source Port:        {source_port}\n"
        f"Failed Attempts:    {failed_logons}\n"
        f"Logon Type:         {logon_type}\n"
        f"Failure Reason:     {failure_reason}\n"
        f"Timestamp:          {timestamp}"
    )
    recommended_actions = (
        f"1. Block source IP {source_ip_address} at the perimeter firewall.\n"
        f"2. Check auth logs for '{account_name}' for suspicious activity.\n"
        f"3. Enforce a password reset and verify MFA settings."
    )
```

As you can tell, when `is_brute_force_attack` is `True`, Python will execute the entire code block, assigning the appropriate severity badge, alert message, incident details, and recommended actions to their respective variables.

On the flip side, if the condition evaluates to `False`, Python will simply skip the entire block and none of these assignments will occur.

Alright, but what about the other types of suspicious login activity? How should we handle them?

### When One Decision Isn't Enough: The `elif` Statement 

The `elif` statement is short for _else if_. Think of it as giving your program another chance to make a decision when the previous condition wasn't met.

You can use as many `elif` statements as you need to check for additional conditions. Python will evaluate them from top to bottom and execute the first block that evaluates to `True`, skipping the rest.

Let's look at a simplified example to make this clearer:

```python
if is_brute_force_attack:
    print("[CRITICAL] Potential Brute-Force Attack Detected!")

elif has_too_many_known_ip_logon_failures:
    print("[HIGH] Excessive Failed Remote Logons")

elif is_logon_failure_from_unknown_source:
    print("[MEDIUM] Failed Remote Logon from Unknown IP")
```

Here's what's happening:

1. Python first checks `is_brute_force_attack`. If it's `True`, it displays the corresponding message and skips the remaining conditions.
2. If the condition above is `False`, Python checks `has_too_many_known_ip_logon_failures`. If it's `True`, it displays the second message.
3.  If the condition above is `False`, Python now moves on to `is_logon_failure_from_unknown_source` and checks whether that condition is `True`, and ... You get the idea.

Going back to our security tool, we'll make use of two `elif` statements to get the appropriate notifications ready for both _excessive failed logons from known IP addresses_ and _failed remote logons from unknown sources_, like so:

```python
if is_brute_force_attack:
    # critical notification
    ...

elif has_too_many_known_ip_logon_failures:
    # high-priority notification
    severity_badge = "[HIGH]"
    alert_banner = "SECURITY WARNING"
    alert_summary = "Excessive Failed Remote Logons"
    incident_details = (
        f"Account:            {account_name}\n"
        f"Source IP:          {source_ip_address}\n"
        f"Source Port:        {source_port}\n"
        f"Failed Attempts:    {failed_logons}\n"
        f"Logon Type:         {logon_type}\n"
        f"Failure Reason:     {failure_reason}\n"
        f"Timestamp:          {timestamp}"
    )
    recommended_actions = (
        f"1. Verify if activity from {source_ip_address} is legitimate.\n"
        f"2. Contact '{account_name}' to confirm login tries.\n"
        f"3. Check for outdated saved credentials.\n"
        f"4. Monitor account for further failed tries."
    )

elif is_logon_failure_from_unknown_source:
    # medium-priority notification
    severity_badge = "[MEDIUM]"
    alert_banner = "SECURITY NOTICE"
    alert_summary = "Failed Remote Logon from Unknown IP"
    incident_details = (
        f"Account:            {account_name}\n"
        f"Source IP:          {source_ip_address}\n"
        f"Source Port:        {source_port}\n"
        f"Logon Type:         {logon_type}\n"
        f"Failure Reason:     {failure_reason}\n"
        f"Timestamp:          {timestamp}"
    )
    recommended_actions = (
        f"1. Check {source_ip_address} reputation and geolocation.\n"
        f"2. Monitor for repeated login attempts."
    )
```

Now, depending on which condition in the _Chain Decision_ evaluates to `True`, your security tool will prepare the corresponding notification with the appropriate severity level, incident details, and recommended actions.

But what happens when none of these conditions are satisfied? Should your tool simply do nothing?

Not quite! We still need a way to handle that situation. And that's exactly what the `else` clause is for.

### And If Nothing Else Works? Meet the `else` Clause

The `else` clause is your catch-all safety net at the very end of a _Decision Chain_. It **acts as a fallback** that runs only when none of the preceding `if` or `elif` conditions were met.

Unlike `if` and `elif`, the `else` clause doesn't need a condition of its own. 

Let's see how it works with the simplified version of our security tool:

```python
if is_brute_force_attack:
    print("[CRITICAL] Potential Brute-Force Attack Detected!")

elif has_too_many_known_ip_logon_failures:
    print("[HIGH] Excessive Failed Remote Logons")

elif is_logon_failure_from_unknown_source:
    print("[MEDIUM] Failed Remote Logon from Unknown IP")

else:
    print("[LOW] No Suspicious Login Activity Detected")
```

As you can see, if none of the previous three conditions is `True`, Python will reach the `else` clause, displaying the informational message and concluding the _Decision Chain_.

Bringing that logic into our security tool, we'll make use of the `else` clause to prepare an _Informational Notification_ when no suspicious login activity was detected in the event:

```python
if is_brute_force_attack:
    # critical notification
    ...

elif has_too_many_known_ip_logon_failures:
    # high-priority notification
    ...

elif is_logon_failure_from_unknown_source:
    # medium-priority notification
    ...

else:
    # informational notification
    severity_badge = "[LOW]"
    alert_banner = "SECURITY INFORMATION"
    alert_summary = "No Suspicious Login Activity Detected"
    incident_details = (
        f"Account:            {account_name}\n"
        f"Source IP:          {source_ip_address}\n"
        f"Logon Type:         {logon_type}\n"
        f"Timestamp:          {timestamp}"
    )
    recommended_actions = f"No immediate action required. Continue monitoring."
```

This way, the analyst always gets feedback instead of being left wondering what happened.

Pretty cool 😎, right? You've just taught your security tool how to make decisions and take different paths depending on the situation!

But we aren't done yet, we still need to present all that information to the analyst in a clear, easy-to-read format so they can quickly understand what's happening, assess the situation, and take the appropriate action. 

But before we get to that, let's look at a few other ways Python lets you control the flow of your program.

## Nested Conditionals - Making Decisions Within Decisions

A **nested conditional** is simply a _Decision Chain_ inside another _Decision Chain_. 

In other words, you can use an `if`, `elif`, `else` statement inside an existing conditional block to make more additional decisions.

For example, let's say you want to check whether an administrative account or a standard user account was involved during a _failed remote logon from an unknown IP address_. You could do the following:

```python
if is_logon_failure_from_unknown_source:
    print("[MEDIUM] Failed Remote Logon from Unknown IP")

    if is_admin_account:
        print("[HIGH] Administrative Account Involved!")
    else:
        print("[INFO] Standard User Account Involved")
```

Here, Python is checking first whether the login failure came from an unknown source, if it did, Python then runs that block of code and makes a second decision to check if the account involved was an administrative or a standard user account. 

Notice that Python only evaluates the inner _Decision Chain_ if the outer condition is `True`. 

### Look Out for the Boomerang!  Keeping Your Conditionals Clean

While nested conditionals are useful, please **don't over do them!**. 

Too many levels of nested conditionals only make your code difficult to follow, understand, and maintain. Take a look at the following example:

```python
if is_user_authenticated:
    print("[INFO] User authenticated")

    if has_valid_session:
        print("[INFO] Valid session")

        if has_required_permissions:
            print("[INFO] Required permissions confirmed")

            if is_device_trusted:
                print("[SUCCESS] Access Granted!")
            else:
                print("[WARNING] Access Denied: Untrusted Device")
        else:
            print("[WARNING] Access Denied: Insufficient Permissions")
    else:
        print("[WARNING] Access Denied: Invalid Session")
else:
    print("[WARNING] Access Denied: Authentication Failed")
```

What you're seeing here is known as **Arrow Code** (a.k.a the _Pyramid of Doom_): the more conditions you nest, the further your code gets pushed to the right, making it look like a _Boomerang!_ 🪃

As you can imagine, this can quickly become a nightmare when you need to add more conditions to your code or troubleshoot existing ones.

So, as a best practice, try not to go more than 2 or 3 levels deep.

In some cases, you can avoid unnecessary nesting if two or more conditions can be evaluated together using a _Boolean expression_. For example:

```python
if (
    is_user_authenticated and
    has_valid_session and
    has_required_permissions and
    is_device_trusted
):
    print("[SUCCESS] Access Granted!")
else:
    print("[WARNING] Access Denied!")
```

Much cleaner, right?

Another technique to dodge the Boomerang🪃 anti-pattern is to use a **Guard Clause**. 

A _guard clause_ is simply a check placed at the very beginning of a code block that stops execution if a certain condition isn't met. You'll commonly see them used with a `return` statement inside functions (which we'll cover later).

But since we aren't using functions just yet, we can use the exact same idea to stop the program early when something goes wrong. So, let's put this into practice:

```python
if not is_user_authenticated:
    print("[WARNING] Access Denied: Authentication Failed")
    return

if not has_valid_session:
    print("[WARNING] Access Denied: Invalid Session")
    return

if not has_required_permissions:
    print("[WARNING] Access Denied: Insufficient Permissions")
    return

if not is_device_trusted:
    print("[WARNING] Access Denied: Untrusted Device")
    return

print("[SUCCESS] Access Granted!")
```

Notice how each condition is checked separately. If one of them isn't satisfied, the program displays the corresponding message and exits immediately.

As you can see, there are different ways to dodge the Boomerang 🪃 anti-pattern. So, if you ever find yourself nesting too many conditionals, take a step back and see if there's a simpler way to express your logic.

Remember, the goal isn't about writing complicated decision-making logic, it's to keep your program's decisions clear, predictable, and easy to maintain.

###  When Should You Use Nested Conditionals?

**Nested conditionals** are particularly useful when your program needs to make  decisions in stages, where one decision determines whether another needs to be made.

The key idea is that some decisions only make sense after another condition has been satisfied first.

## Ternary Operator - The Art of One-Line Decisions

The **ternary operator** is a concise, single-line way to write an `if-else` statement. 

For example, imagine one of the security tools you're developing needs to decide whether an user account is locked or still active. You could simply use a regular `if-else` statement to make that decision:

```python
LOCKED = "LOCKED"
ACTIVE = "ACTIVE"
is_account_locked = False

if is_account_locked:
    account_status = LOCKED
else:
    account_status = ACTIVE

print(f"Account Status: {account_status}")
```

But since you're choosing between two possible values here, you can simplify things using the **ternary operator** like so:

```python
LOCKED = "LOCKED"
ACTIVE = "ACTIVE"
is_account_locked = False

account_status = LOCKED if is_account_locked else ACTIVE

print(f"Account Status: {account_status}")
```

Four lines down to one! Pretty neat, right? 😎

But how do you read this expression? Don't worry, it's actually quite simple:

- If `is_account_locked` evaluates to `True`, assign `LOCKED` to `account_status`.
- Otherwise, assign `ACTIVE` to `account_status`.

Here's the basic formula for writing a **ternary operator**, just in case you ever need it:

```python
variable = value_when_true if condition else value_when_false
```

### When to Avoid the Ternary Operator

As handy as the ternary operator is, it's not the right tool for every situation.

Never use it when your decision-making logic is complex. If you need to evaluate multiple conditions, stick with a standard _Decision Chain_. 

Another trap to avoid is chaining multiple ternary operators together. Although Python allows it, doing so can quickly make your code hard to read, understand, and maintain. Take the following example:

```python
LOCKED = "LOCKED"
ACTIVE = "ACTIVE"
is_account_locked = False
is_account_disabled = True

account_status = LOCKED if is_account_locked else DISABLED if is_account_disabled else ACTIVE
```

Sure, it works, but the more conditions you add, the harder it becomes to understand what's happening at first glance.

So, a standard _Decision Chain_ makes the same logic much easier to follow:

```python
...

if is_account_locked:
    account_status = LOCKED
elif is_account_disabled:
    account_status = DISABLED
else:
    account_status = ACTIVE
```

Remember, the **ternary operator** is meant to simplify simple decisions, not turn your code into a puzzle. When in doubt, prioritize readability over writing fewer lines of code!

## Match-Case - One Value, Multiple Possibilities

Introduced in Python 3.10, the `match-case` statement is another way to make decisions in Python. It simply takes a value and checks it against a set of possible options, running the corresponding block of code when an option matches. 

Let's see it in action:

```python
match account_status:
    case "LOCKED":
        print("[WARNING] Account is locked!")

    case "UNDER_REVIEW":
        print("[WARNING] Account is under investigation.")

    case "DISABLED":
        print("[INFO] Account is disabled.")

    case "PENDING":
        print("[INFO] Account is awaiting activation.")

    case "ACTIVE":
        print("[SUCCESS] Account is active.")

    case _:
        print("[UNKNOWN] Unrecognized account status.")
```

As you can see, Python is checking the value of `account_status` against each `case`. When a match is found, the corresponding block of code is executed displaying the right message. The `_` option is called the **catch-all case** and it works similar to the `else` clause, catching any value that wasn't matched by the previous cases.

At this point, you might be thinking: _Isn't this pretty much the same as an `if-elif-else` Decision Chain?_

Well, yes, for simple comparisons like these, they do pretty much the same job. But the real superpower of `match-case` lies in something called **Structural Pattern Matching**. 

You see, while checking strings or numbers is great, `match-case` can go much further and inspect the _shape_ and _structure_ of your data. This means you can match not only individual values, but also patterns inside _lists_, _tuples_, and other data structures.

Let's take a look:

```python
account_info = ["LOCKED", "admin"]

match account_info:
    case ["LOCKED", "admin"]:
        print("[HIGH] Administrative account is locked!")

    case ["LOCKED", username]:
        print(f"[WARNING] Account {username} is locked!")

    case ["UNDER_REVIEW", username]:
        print(f"[WARNING] Account {username} is under investigation.")

    case ["DISABLED", username]:
        print(f"[INFO] Account {username} is disabled.")

    case ["ACTIVE", username]:
        print(f"[SUCCESS] Account {username} is active.")

    case _:
        print("[UNKNOWN] Unrecognized account information.")
```

Here, Python is looking at the structure of `account_info`. The first item represents the _account status_, while the second represents the _username_. It then checks each `case` for a specific combination:

1. `case ["LOCKED", "admin"]`: Matches a locked account belonging to `admin`.
2. `case ["LOCKED", username]`: Matches any locked account and stores the username in the `username` variable.
3. `case ["UNDER_REVIEW", username]`: Matches an account under investigation and stores the username in the `username` variable.
4. `case ["DISABLED", username]`: Matches a disabled account and captures the username in the `username` variable.
5. `case ["ACTIVE", username]`: Matches an active account and captures the username  in the `username` variable.
6. `case _`: Catches any account information that doesn't match the previous patterns.

As you can tell, with the current value of `account_info`, the first `case` block is the one being executed. However, if `account_info` had the value `["UNDER_REVIEW", "jsmith"]`, the third `case` block would be executed instead.

Don't worry if some of this still feels a little unfamiliar. Once we start exploring _lists_, _tuples_, and _dictionaries_ later on, everything will click into place.

Another handy feature of  **Structural Pattern Matching** is that you can group multiple values into a single case using the `|` operator. 

For example:

```python
match account_status:
    case "LOCKED" | "UNDER_REVIEW":
        print("[WARNING] Account requires security attention!")

    case "DISABLED" | "PENDING":
        print("[INFO] Account is not currently active.")

    case "ACTIVE":
        print("[SUCCESS] Account is active.")

    case _:
        print("[UNKNOWN] Unrecognized account status.")
```

As you can see, instead of writing a separate case for each status check, you can simply use the `|` operator to match multiple possibilities in the same case.

And that's the beauty of `match-case`! It opens the door to much more flexible ways of making decisions, specially when working with structured data.

## Turning Our Security Logic Into Something We Can See

What a ride! You now know all the ways to make Python think and decide. But now, it's time to get back to finishing our security notifier.

So far, our tool knows how to react to different login activity and get the right details ready for the analyst. Now we just need to figure out one last thing: how to show it on the screen.

We want the security analyst to look at their screen and immediately gets what's going on. So, let's build a simple but intuitive terminal UI to organize the information and make it look a little more professional.

Let's start with a few structural elements, like the _separators_, to divide the different sections of the program's output:

```python
# horizontal separators
TOTAL_WIDTH = 70
DIVIDER_FAT = "=" * TOTAL_WIDTH
DIVIDER_SKINNY = "-" * TOTAL_WIDTH
```

Next, we'll define a few variables that will help formatting the _header_ and dynamically calculate the spacing needed to align its elements:

```python
# --- header formatting ---
HEADER_TITLE = "SENTINEL SECURITY"
padding_width = TOTAL_WIDTH - len(severity_badge)
dashboard_header = f"{HEADER_TITLE:<{padding_width}}{severity_badge}"
```

Finally, let's put everything together.  We'll use simple `print()` statements to display the different sections, like so:

```python
# --- terminal UI ---
print()
print(DIVIDER_FAT)

# --- header ---
print(f"{dashboard_header}")

print(DIVIDER_SKINNY)

# --- security notification ---
print()
print(f"{alert_banner}")
print()
print(f"{alert_summary}")

print(DIVIDER_SKINNY)

# --- incident details ---
print()
print("INCIDENT DETAILS")
print()
print(incident_details)

print(DIVIDER_SKINNY)

# --- recommended actions ---
print()
print("RECOMMENDED ACTIONS")
print()
print(f"{recommended_actions}")

print()
print(DIVIDER_FAT)

print()
```

And with that, we've got a basic terminal UI up and running!

Now, when a brute-force attack is detected, the security analyst will see something like this:

![Desktop View](/assets/2026-12-14-python-for-cybersecurity-making-decisions-with-conditional-statements/20261212211259.png)

And when no suspicious login activity is detected, the output will  look something like:

![Desktop View](/assets/2026-12-14-python-for-cybersecurity-making-decisions-with-conditional-statements/20261212211144.png)

Not bad, right? However something is still missing... it feels a little lifeless!

Let's bring our terminal UI to life with a splash of color using **ANSI escape sequences**, a few emojis, and some text indentation. Because, who says security tools have to look boring? 😎

## Giving Our Terminal UI Some Personality

Security analysts deal with enough alerts already. The last thing they need is a wall of plain text hiding what actually matters.

Let's spruce up our terminal UI with some colors, emojis, and simple formatting tricks to make the analyst's job a little easier.

### Introducing ANSI escape sequences

An **ANSI escape sequence** is simply a string of characters that tells the terminal to perform an action instead of being printed on the screen. You can use them for example to move the terminal cursor to a specific row and column, wipe out the entire screen, or insert and delete lines of characters, though here, we'll use them to apply some _style and color text_ to our terminal UI.

An **ANSI escape sequence** can take different forms depending on the action you want to perform, but to style or apply simple color text, it commonly follows this structure:

```
\033[<formatting_options>m
```

- The `ESC` character (often written as `\033`, `\x1b`, or `\e`) indicates the _begin of the sequence_.
- The `[` character marks the start of the _formatting options_.
- `<formatting_options>` are the _formatting options_ you want to apply.
- The final letter indicates the _end of the sequence_ but also tells the terminal which action to perform using the _formatting options_. In this case, the `m` character is telling the terminal to apply some _text formatting_. There are other commands like `H` to move the cursor or `J` to clear the screen.

Let's cut the crap, an example is worth a thousand words, so here it is in action:

```python
print("\033[31mSENTINEL SECURITY")
```

The `31` formatting option tells the terminal to display the text in red, as you can see here:

![Desktop View](/assets/2026-12-14-python-for-cybersecurity-making-decisions-with-conditional-statements/20261209174910.png)

Of course there are several other colors you can use, such as `34` for blue, `33` for yellow, `32` for green, and `36` for cyan:

![Desktop View](/assets/2026-12-14-python-for-cybersecurity-making-decisions-with-conditional-statements/20261209175501.png)

But colors aren't the only way to style your text. ANSI escape sequences also support different text styles, such as bold `1`,  italic `3`, and underline `4`:

![Desktop View](/assets/2026-12-14-python-for-cybersecurity-making-decisions-with-conditional-statements/20261209192835.png)

Pretty slick, eh?

We could spend all day long exploring ANSI escape sequences and their many formatting options, but that would be total overkill for this small project.

If you're curious and want to dig a little deeper, here are two great resources to get you started on the topic:

- [ANSI Control Sequences by Nicholas Morris](https://nicholas-morris.com/articles/ansi-codes)
- [ANSI Color Codes](https://gist.github.com/fnky/458719343aabd01cfb17a3a4f7296797#color-codes)

### Defining Our Color Palette

Now that we know how ANSI escape sequences work, we'll define a few constants to represent the **color palette** of our terminal UI.

We'll use the _bright versions_ of red, yellow, green, blue, and cyan, along with a bold text style and a reset sequence.

Here's our color palette:

```python
# terminal colors
COLOR_RESET =   "\033[0m"
COLOR_BOLD =    "\033[1m"
COLOR_RED =     "\033[91m"  # Bright red
COLOR_GREEN =   "\033[92m"  # Bright green
COLOR_YELLOW =  "\033[93m"  # Bright yellow
COLOR_BLUE =    "\033[94m"  # Bright blue
COLOR_CYAN =    "\033[96m"  # Bright cyan
COLOR_BLACK =   "\033[90m"  # Bright black
```

Notice the `COLOR_RESET` constant? This is important because terminal colors stay active until you turn them off. The `0` formatting option resets the text back to normal so your styling doesn't bleed into the lines that follow.

### Matching Colors to Alert Severity

With our color palette ready, we just need a way to select the appropriate color based on the suspicious login activity detected by our notifier.

Remember the different severity levels we defined earlier? We'll use them to determine which color should be applied:

```python
if is_brute_force_attack:
    # critical notification
    ...
    severity_color = COLOR_RED
    ...

elif has_too_many_known_ip_logon_failures:
    # high-priority notification
    ...
    severity_color = COLOR_YELLOW
    ...

elif is_logon_failure_from_unknown_source:
    # medium-priority notification
    ...
    severity_color = COLOR_BLUE
    ...

else:
    # informational notification
    ...
    severity_color = COLOR_GREEN
    ...
```

As you can see, `severity_color` will hold the appropriate ANSI escape sequence depending on the detection result.

### Spicing Things Up with Emojis

Colors are great, but we can do better.

Right now, this looks way too plain and kind of boring:

```python
alert_banner = "SECURITY ALERT"
```

Let's toss an emoji in there to make it actually grab attention:

```python
alert_banner = "SECURITY ALERT 🚨"
```

And just like with our color palette, we'll pick a different banner message and emoji for each severity level:

```python
if is_brute_force_attack:
    # critical notification
    ...
    severity_color = COLOR_RED
    alert_banner = "SECURITY ALERT 🚨"
    ...

elif has_too_many_known_ip_logon_failures:
    # high-priority notification
    ...
    severity_color = COLOR_YELLOW
    alert_banner = "SECURITY WARNING ⚠️"
    ...

elif is_logon_failure_from_unknown_source:
    # medium-priority notification
    ...
    severity_color = COLOR_BLUE
    alert_banner = "SECURITY NOTICE 📢"
    ...

else:
    # informational notification
    ...
    severity_color = COLOR_GREEN
    alert_banner = "SECURITY INFORMATION ✅"
    ...
```

Now our notifier can communicate the severity of an event through both color and text.

Simple, but effective!

### Giving Our Text Some Breathing Room

Next, we're are going to improve the readability of our terminal output by adding some indentation. 

I find that 4 spaces to the left of text provide a nice amount of breathing room without pushing the text too far away from the left edge. 

Let's keep things simple and define a constant for that:

```python
# text indentation
INDENT = "    "
```

With this in place, you can simply prepend `INDENT` to any text you want to move slightly to the right.

For example, instead of displaying our _recommended actions_ simply like this:

```python
recommended_actions = (
    f"1. Block source IP {source_ip_address} at the perimeter firewall.\n"
    f"2. Check auth logs for '{account_name}' for suspicious activity.\n"
    f"3. Enforce a password reset and verify MFA settings."
)
```

We can apply our indentation constant like so:

```python
recommended_actions = (
    f"{INDENT}1. Block source IP {source_ip_address} at the perimeter firewall.\n"
    f"{INDENT}2. Check auth logs for '{account_name}' for suspicious activity.\n"
    f"{INDENT}3. Enforce a password reset and verify MFA settings."
)
```

Now the text will have some breathing room, making it much easier for the security analyst to read and scan.

I'll apply this indentation wherever I think it improves the overall layout. Don't worry, you'll have the complete source code at the end so you can see exactly where I've used it.

### Bringing Everything Together

Alright! We've got our colors, emojis, and indentation ready. All that's left is to apply the formatting to the terminal UI. 

Let's take a look:

```python
# --- terminal UI ---
print()
print(DIVIDER_FAT)

# --- header ---
print(f"{COLOR_BOLD}{severity_color}{section_header}{COLOR_RESET}")

print(DIVIDER_SKINNY)

# --- security notification ---
print()
print(f"{severity_color}{alert_banner}{COLOR_RESET}")
print()
print(alert_summary)

print(DIVIDER_SKINNY)

# --- incident details ---
print()
print(f"{COLOR_CYAN}INCIDENT DETAILS 📋{COLOR_RESET}")
print(incident_details)

print(DIVIDER_SKINNY)

# --- recommended actions ---
print()
print(f"{COLOR_BOLD}RECOMMENDED ACTIONS 🛠️{COLOR_RESET}")
print(f"{recommended_action}")

print()
print(DIVIDER_FAT)
```

And that's it! Our security notifier now has some color and personality:

![Desktop View](/assets/2026-12-14-python-for-cybersecurity-making-decisions-with-conditional-statements/20261213142549.png)

But more importantly, the analyst can spot critical events right away and respond accordingly.

I'd say our boss is going to be pretty pleased with the result! 😎

And as promised, [here's the complete source code for this little project](https://github.com/jjeuribe/python-for-cybersecurity/blob/main/src/python-for-cybersecurity-making-decisions-with-conditional-statements/conditional_statements_example.py) . Take your time going through it piece by piece, experiment with the formatting, and have fun making it your own!

## Challenge Time - Building a Windows Security Notification System

Alright, time for you to put everything you've learned throughout this article into practice 🫡

In the [previous challenge](https://jjeuribe.github.io/posts/python-for-cybersecurity-evaluating-situations-with-boolean-expressions/#challenge-time---detecting-unusual-windows-process-activity), you built a couple detection rules capable of identifying suspicious Windows process activity using _Boolean expressions_. But detecting suspicious behavior is only half the job, now you need to report it.

As the professional SOC analyst you're, your next task is to build a _Windows Security Notification System_ that evaluates the detection results and generates security alerts based on the severity of the activity.

Your notification system must satisfy the following requirements:

1. **High-priority notification:** If high-risk process activity is detected, generate a high-severity alert highlighting the suspicious behavior and recommending immediate investigation.
2. **Medium-priority notification:** If either an Office application spawns a script interpreter or a process is executed from an unusual directory, generate a medium-severity alert recommending further investigation.
3. **Informational notification:** If none of the previous suspicious activity patterns were detected, generate a low-severity notification indicating that no immediate action is required.

Your notification system should also provide a clear and organized terminal UI containing the following elements:

- **Alert severity:** Display the severity level using an appropriate color and icon.
- **Alert summary:** Provide a short explanation of the detected activity.
- **Incident details:** Display relevant information about the affected workstation, user, process, and timestamp.
- **Detection results:** Show which detection rules were triggered.
- **Recommended actions:** Provide practical next steps for the security analyst.

Below is an example of the security alert system proposal you will build and present to your boss:

![Desktop View](/assets/2026-12-14-python-for-cybersecurity-making-decisions-with-conditional-statements/20261212131755.png)

Don't worry, I'll provide you with the starter code, so you can focus on writing the conditional statements to make everything work. 

Use whatever approach you consider best. See if you can leverage a _Decision Chain_, _ternary operators_, or any other technique you've learned. It's your call!

So here we go:

```python
# --- detection constants ---
EVENT_ID_PROCESS_CREATION = 4688
PARENT_PROCESS_WORD = "winword.exe"
CHILD_PROCESS_POWERSHELL = "powershell.exe"

# --- event data ---
event_id = 4688
computer_name = "WKSTN-042"
user_name = "jdoe"
parent_process_name = "winword.exe"
process_name = "powershell.exe"
process_path = "C:\\Users\\Public\\powershell.exe"
is_temp_directory = True
integrity_level = "High"
timestamp = "2026-06-12T09:15:43Z"

# --- detection rules ---

# Is this a process creation event? (Event ID 4688)
is_process_creation = event_id == EVENT_ID_PROCESS_CREATION

# Is the parent process Microsoft Word?
is_parent_word_process = parent_process_name == PARENT_PROCESS_WORD

# Is the child process PowerShell?
is_child_powershell_process = process_name == CHILD_PROCESS_POWERSHELL

# Detect script interpreters spawned by Office applications
is_office_spawned_shell = (
    is_process_creation and
    is_parent_word_process and
    is_child_powershell_process
)

# Detect process execution from an unusual directory
is_unusual_directory_execution = is_temp_directory

# Detect high-risk process execution
# (Office-spawned shell + unusual directory)
is_high_risk_process_activity = (
    is_office_spawned_shell and
    is_unusual_directory_execution
)

# --- UI Theme ---

# terminal colors
COLOR_RESET =   "\033[0m"
COLOR_BOLD =    "\033[1m"
COLOR_RED =     "\033[91m"  # Bright red
COLOR_GREEN =   "\033[92m"  # Bright green
COLOR_YELLOW =  "\033[93m"  # Bright yellow
COLOR_BLUE =    "\033[94m"  # Bright blue
COLOR_CYAN =    "\033[96m"  # Bright cyan
COLOR_BLACK =   "\033[90m"  # Bright black

# horizontal separators
TOTAL_WIDTH = 60
DIVIDER_FAT = "=" * TOTAL_WIDTH
DIVIDER_SKINNY = "-" * TOTAL_WIDTH

# text indentation
INDENT = "  "

# --- alert notifications ---

if is_high_risk_process_activity:
    # critical notification
    # TODO: What happens when a high-risk condition is met?
    # Think about which alert properties should be used, like
    # severity, color, icon, headline, summary,recommended actions, etc.
    pass

elif is_office_spawned_shell or is_unusual_directory_execution:
    # medium-priority notification
    # TODO: What alert properties should be used here?
    pass

    if is_office_spawned_shell:
        # TODO: You already know you're dealing with a medium-priority
        # alert. How can you determine which suspicious behavior
        # triggered this and provide the appropriate messages and
        # recommended actions?
        pass
    else:
        # TODO: What other scenario could have triggered this notification?
        # Provide a different summary and recommended actions for this case.
        pass

else:
    # informational notification
    # TODO: What should happen when none of the previous conditions are met?
    # Generate an informational notification.
    pass

incident_details = (
    f"{INDENT}{COLOR_BLACK}Host:{COLOR_RESET}               {computer_name}\n"
    f"{INDENT}{COLOR_BLACK}User:{COLOR_RESET}               {user_name}\n"
    f"{INDENT}{COLOR_BLACK}Event ID:{COLOR_RESET}           {event_id}\n"
    f"{INDENT}{COLOR_BLACK}Timestamp:{COLOR_RESET}          {timestamp}\n\n"
    f"{INDENT}{COLOR_BLACK}Parent Process:{COLOR_RESET}     {parent_process_name}\n"
    f"{INDENT}{COLOR_BLACK}Child Process:{COLOR_RESET}      {process_name}\n"
    f"{INDENT}{COLOR_BLACK}Process Path:{COLOR_RESET}       {process_path}\n"
    f"{INDENT}{COLOR_BLACK}Integrity Level:{COLOR_RESET}    {integrity_level}"
)

# --- header formatting ---
DASHBOARD_HEADER = "🛡️  SECURITY ALERT SYSTEM"
DASHBOARD_FOOTER = f"STATUS: {alert_status}"
header_right_edge = (TOTAL_WIDTH + len(DASHBOARD_HEADER)) // 2
footer_right_edge = (TOTAL_WIDTH + len(DASHBOARD_FOOTER)) // 2

# --- terminal UI ---
print()

# --- dashboard header ---
print(DIVIDER_FAT)
print(f"{COLOR_BOLD}{COLOR_BLUE}{DASHBOARD_HEADER:>{header_right_edge}}{COLOR_RESET}")
print(DIVIDER_FAT)
print()

# --- alert level ---
print(f"{INDENT}{alert_severity_icon} ALERT LEVEL: {COLOR_BOLD}{alert_severity_color}{alert_severity.upper()}{COLOR_RESET}")
print()
print(f"{INDENT}{alert_headline}")
print()
print(f"{alert_summary}")
print()

# --- incident details ---
print(DIVIDER_SKINNY)
print(f"{INDENT}📋 {COLOR_CYAN}INCIDENT DETAILS{COLOR_RESET}")
print(DIVIDER_SKINNY)
print()

print(f"{incident_details}")
print()

# --- detection results ---
print(DIVIDER_SKINNY)
print(f"{INDENT}🔍 {COLOR_CYAN}DETECTION RESULTS{COLOR_RESET}")
print(DIVIDER_SKINNY)
print()

# TODO: Can you make the detection results more informative?
# Use ternary operators to dynamically display the appropriate
# icon and detection status depending on each Boolean expression.
print(f"{INDENT}Office spawned PowerShell")
print(f"{INDENT}Unusual directory execution")
print(f"{INDENT}High-risk process activity")
print()

# --- recommended actions ---
print(DIVIDER_SKINNY)
print(f"{INDENT}🛡️  {COLOR_CYAN}RECOMMENDED ACTIONS{COLOR_RESET}")
print(DIVIDER_SKINNY)
print()

print(f"{recommended_actions}")
print()

# --- dashboard footer ---
print(DIVIDER_FAT)
print(f"{alert_severity_color}{DASHBOARD_FOOTER:>{footer_right_edge}}{COLOR_RESET}")
print(DIVIDER_FAT)

print()
```

Take your time, read through the code, and think about what needs to happen under each condition.

Take a look at the proposed mockups to get an idea of the expected structure, messages, and information presented to the security analyst. 

Give it your best shot, and good luck! 👊

And just in case you need a little help, [here's my solution](https://github.com/jjeuribe/python-for-cybersecurity/blob/main/src/python-for-cybersecurity-making-decisions-with-conditional-statements/conditional_statements_challenge_solution.py). Is yours anything like mine? 😉

Thanks for reading, and I'll see you in the next one! 🚀
