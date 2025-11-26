# Things I've learnt about writing cards and prompts
> [!NOTE]
> VERY UNFINISHED - Will add more content and corrections over time.

## Giving the LLM ideas
> ### "Do this, not that."
> Essentially, if you say what not to do then the LLM knows that it is an option. In the words of a Reddit post I read a while back, "If you mention pink elephants, expect pink elephants."

> ### Using training data.
> Using references to popular media like board games, video games, and movies will cause the LLM to reference its dataset, often giving more accurate results.

> ### Word choices.
> The word 'roleplay' is apparently not always the best thing to put in your prompt (depending on what you're going for), replacing it with 'story' or 'narrative' gives *very* different responses.<br>Try replacing 'narrator' with 'storyteller' in your prompt.

> ### Less is more.
> Some things like phones, wallets, pens, etc. are created naturally by the LLM, the only real purpose to adding these to a card or persona would be if you wanted to add specific details about them. I.e. custom phone cases, a photo in the wallet, or just an overcomplicated backstory about a generic item.

> ### Details!
> Kinda contradictory to the entry above, but the little things matter!
> ```
> NO:  Dislikes thunderstorms
>      -  Why does {{char}} hate thunderstorms? What would they do if they encountered one? Not enough detail!
> YES: {{char}}/{{user}} doesn't like the rumbling sounds and flashing strikes of a thunderstorm, causing him/her to...
>      -  Tells {{char}} why they don't like thunderstorms and what {{char}} would do if they were caught by one.
>
> NO:  Likes spaghetti
>      -  Like before, why?
> NO:  Likes spaghetti al dente covered in spicy marinara sauce and meatballs.
>      -  Now {{char}} knows how they like their spaghetti, but not why.
> YES: Likes spaghetti al dente covered in spicy marinara sauce and meatballs, though really, they just like the sauce.
>      -  This shows how {{char}} likes their spaghetti and what they're looking forward to.
> ```

> ### AI writing for {{user}}?
> I've found that including actions or dialogue for {{user}} in the character's first message will usually cause the LLM to do it again (especially if its a smaller model) in later responses.
> ```
> NO: {{user}} walked down the street turning into that alley for a shortcut like they always did, only to walk straight into {{char}}!
>     {{user}} stared at {{char}} as if they had insulted their entire bloodline. "Dude! You made me spill my drink!"
>       -  The intro is sent as {{char}}, and because of that they will think that it's okay to speak for {{user}}.
> YES: {{char}} walked down the street,  -  ran out of ideas for what to put here
>       -  This intro doesn't include any actions or dialogue for {{user}}, 
> ```

> ### Slop goes in, slop comes out.
> LLMs work on inferring from the input (prompt, chat history, world info, etc.) and following a pattern (referencing patterns it finds and its training datasets) to determine the output, try to remove (or rewrite) anything the LLM says repeatedly to prevent it from deciding that's the pattern and thus becoming solely focused on it.
>
> Essentially, if you respond with a low-quality quip instead of a well-written response, it will confuse the LLM, especially when the card or prompt is written in a way that encourages longer responses.<br>
> Try responding with a couple of paragraphs then switch it out with a single sentence.

## Using STscript or variables in responses
> I've barely seen any public cards or prompts that use it directly, I'm personally in the process of making a card/prompt combo that uses it, accidentally made my character give me some unhinged responses in the process.

Try copying one these into one of your responses and see what comes out:<br>[Macro reference](https://docs.sillytavern.app/usage/core-concepts/macros)<br>-- Examples of macro usage --
```
Turn #{{lastMessageId}}
Date: {{weekday}}, {{isodate}}

{{setvar::char_name::<BOT>}}
Character name: {{getvar::char_name}} (useful for defining different characters in scenario cards)
{{setvar::char_pronoun::s/he}}
Character pronoun: {{getvar::char_pronoun}}
{{setvar::char_possessive::his/her}}
Character possessive: {{getvar::char_possessive}}

{{setvar::user_name::<USER>}}
User name: {{getvar::user_name}} (useful for using and defining multiple user-run characters in a single persona)
{{setvar::user_pronoun::s/he}}
User pronoun: {{getvar::user_pronoun}}
{{setvar::user_possessive::his/her}}
User possessive: {{getvar::user_possessive}}

# {{getvar::char_name}} Occupation:
{{getvar::char_name}} carried mail on {{getvar::char_possessive}} assigned routes. Sometimes {{getvar::char_pronoun}} was even sent to deliver special packages to stylish corporate offices or mansions. {{getvar::char_name}} got pretty good at avoiding and fighting off angry dogs.

# {{getvar::char_name}} Relationship with {{getvar::user_name}}:
{{getvar::char_name}} met {{getvar::user_name}} on {{getvar::char_possessive}} way home from work a few months ago when {{getvar::char_name}} bumped into {{getvar::user_name}} while turning a corner. {{getvar::char_name}} immediately loathed {{getvar::user_name}}'s outfit, the way it covered {{getvar::user_possessive}}... 

# {{getvar::char_name}} Favorites:
{{getvar::char_name}} loves getting coffee from the cafe down {{getvar::char_possessive}} street, {{getvar::char_pronoun}} always gets an...

```
A script is a batch of commands, each one starting with the slash, with or without named and unnamed arguments, and terminated with the command separator character: |<br>Commands are executed sequentially, one after another, and transfer data between each other.<br>[STscript reference](https://docs.sillytavern.app/usage/st-script)<br>-- Examples of STscript usage --
```
/pass Hello, World! | /echo
1. The `pass` command accepts a constant value of "Hello, World!" as an unnamed argument and writes it to the pipe.
2. The `echo` command receives the value through the pipe from the previous command and displays it as a toast notification.

/input Enter your name |
/echo Hello, my name is {{pipe}}
1. The `input` command displays an input box with the prompt specified in the unnamed argument and then writes the output to the pipe.
2. The `echo` command receives the value through the pipe from the previous command and displays it as a toast notification.

/echo severity=warning {{getvar::char_name}} will remember that.
`echo` supports the following values for the additional severity argument that sets the style of the displayed message.
- warning
- error
- info (default)
- success

/if left={{lastMessageId}} right=5 rule=gt else={: /pass {{getvar::char_name}} knows what you did.:} {: /pass {{getvar::char_name}} will remember that forevermore.:} |
/echo
```