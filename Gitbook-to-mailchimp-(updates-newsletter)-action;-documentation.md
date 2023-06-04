# Goal

We want an easy way to send 'newsletter' content by email (and other methods), without having to make this a separate project, duplicate things, take separate steps. 

The approach is:

- Update the Gitbook with the content you want to go into the email/newsletter

- ATM mainly the ["Latest updates"](https://effective-giving-marketing.gitbook.io/unjournal-x-ea-and-global-priorities-research//readme-1/latest-updates) page

- Push the commit (suggest/merge the change) with the #PushNewsletter flag (GUI: put this in the comment on what you are changing

-  it should send *the content of this change* in the body of a (styled) email to everyone on the Mailchimp mailing list (everyone listed in the `SEGMENT_ID` env var on the GitHub repo) 
  


# Information 

Issue started [here](https://github.com/unjournal/unjournal_gitbook/issues/1)

Developer: Fernando Smith  
[commits](https://github.com/unjournal/unjournal_gitbook/commits?author=fernandosmither)

## Further details and extensions

> To check whether the emails were sent successfully, you can check (Github) for the status before the commit, which is a green check mark when sent, a yellow dot while it's on it, and a red cross if it failed

![image](https://github.com/unjournal/unjournal_gitbook/assets/8229168/b94b8ad0-c5ce-453e-8369-76b75565c5ce)

A bunch of content enabling this access and processing is stored in the Github repo under "Actions", "Secrets and variables".

> ... changing the recipients (segments) and email template (newsletter_template) can both be done in just two clicks on the GitHub variables page



# Tools and tech

Uses [this bespoke Github action](https://github.com/fernandosmither/git-full-diff)

> Composite action to get the actual text diff between two commits

> Right now, it only supports getting the added text on modified files, without any diff tags.

[Test repo for this action](https://github.com/fernandosmither/git-full-diff-test)


> I wrote the code as modularly and clean as possible, on a reasonable time frame. Anyone that has programmed in Python for more than one year should be more than capable of extending or editing the code

# Flags

Right now, these are the flags (string you add to your commit message) that will trigger sending an email.

<table>
<tr>
 <td> Flag
 <td> Template
 <td> Recipients
<tr>
 <td>#PushNewsletter
 <td>10073313
 <td>test
</table>

> The Template id is found at the end of the MailChimp url for editing said template.