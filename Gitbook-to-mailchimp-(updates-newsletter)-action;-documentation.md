# Goal

We want an easy way to send 'newsletter' content by email (and other methods), without having to make this a separate project, duplicate things, take separate steps. 

The approach is:

- Update the Gitbook with the content you want to go into the email/newsletter

- ATM mainly the ["Latest updates"](https://effective-giving-marketing.gitbook.io/unjournal-x-ea-and-global-priorities-research//readme-1/latest-updates) page

- Push the commit (suggest/merge the change) with the #PushNewsletter flag (GUI: put this in the comment when you make the suggested/merged change)

-  it should send *the content of this change* in the body of a (styled) email to everyone on the Mailchimp mailing list (everyone listed in the `SEGMENT_ID` env var on the GitHub repo) 
  


# Information 

Issue started [here](https://github.com/unjournal/unjournal_gitbook/issues/1)

Developer: Fernando Smith  
[commits](https://github.com/unjournal/unjournal_gitbook/commits?author=fernandosmither)

## Further details and extensions

> To check whether the emails were sent successfully, you can check (Github) for the status (listed to the left of the 'commit'), which is a green check mark when sent, a yellow dot while it's in process, and a red cross if it failed

![image](https://github.com/unjournal/unjournal_gitbook/assets/8229168/b94b8ad0-c5ce-453e-8369-76b75565c5ce)

A bunch of content enabling this access and processing is stored in the Github repo under "Actions", "Secrets and variables".

> ... changing the recipients (segments) and email template (newsletter_template) can both be done in just two clicks on the GitHub variables page



# Tools and tech

Uses [this bespoke Github action](https://github.com/fernandosmither/git-full-diff)

> Composite action to get the actual 'text diff' between two commits

> Right now, it only supports getting the added text on modified files, without any diff tags.

[Test repo for this action](https://github.com/fernandosmither/git-full-diff-test)

# Flags

Right now, these are the flags (strings you add to your commit message) that will trigger sending an email.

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

# Changing the recipients

Whenever the `#PushNewsletter` flag is triggered, the emails will be sent to the `MAILCHIMP_SEGMENT_ID`, which is a "secret", found on `GitHub > Settings > Secrets and Variables > Actions > Repository Secrets`.

[Direct link for current repo](https://github.com/unjournal/unjournal_gitbook/settings/secrets/actions)

To change it, click on the edit (pen) icon, and type a valid MailChimp segment ID.

## Getting the segment ID

'Segments' is a MailChimp term. It refers to a list of users matching specified criteria.

To see all existing segments, you can go to `MailChimp admin panel > Audience > All contacts`. Then, you can choose a segment, and create a new one.

*DR: Seems like you need to click 'segments' ... scroll down to 'Saved by you', 'regular segments' to get there*.  

After clicking on an existing segment, the ID should be right at the end of the url. Eg: `members?id=<segment_id>&someRandomStuff`:

![image](https://github.com/unjournal/unjournal_gitbook/assets/66154723/b61a27af-08be-474c-b93b-045ecc04dff0)


*DR: I get* `https://us12.admin.mailchimp.com/lists/members?id=1083513#p:1-s:25-sa:last_update_time-so:false`

No ampersands, but I guess the number after `id=` and before the `#` is the one. 
