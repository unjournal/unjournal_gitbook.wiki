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

To see all existing segments, you must send a request to the MailChimp segments API. An easier alternative is to just do it by running a python script. You can follow the steps below:

* First, install the required dependencies:
```bash
pip3 install mailchimp-marketing
```
* Then, create the environment variables
```bash
export MAILCHIMP_API_KEY=<'the secret api key'>
export MAILCHIMP_API_SERVER=<'the MailChimp server'>
```
DR: CHatGPT tells me that the MAILCHIMP_API_SERVER is just the thing after the dash in the API key, e.g., 'us-11'

* Finally, save the following python code to a file, and run it.
```python
import os
import mailchimp_marketing as MailchimpMarketing
from mailchimp_marketing.api_client import ApiClientError

api_key = os.getenv("MAILCHIMP_API_KEY")
api_server = os.getenv("MAILCHIMP_API_SERVER")

try:
    client = MailchimpMarketing.Client()
    client.set_config({
        "api_key": api_key,
        "server": api_server
    })

    response = client.lists.list_segments("1864cf729e")
    print(response)

except ApiClientError as error:
    print("Error: {}".format(error.text))
```

DR: I have saved this as `githubs/unjournal_gitbook/email_client/mailchimp_code_from_wiki.py`

You should get a JSON response like the following:

```json
{ 'segments':
  [
    {
      'id': 10529305,
      'name': 'everyone_subscribed',
      'member_count': 16,
      'type': 'saved',
      'created_at': 'a-date'
    },
  ]
}
```

Please note that there is a hardcoded segment list. The segment list `1864cf729e` should not change, unless we change the account. If for any reason, the segment list were to change, please update this wiki entry. To get it, it's obtainable with the following Python script:

```python
import os
import mailchimp_marketing as MailchimpMarketing
from mailchimp_marketing.api_client import ApiClientError

api_key = os.getenv("MAILCHIMP_API_KEY")
api_server = os.getenv("MAILCHIMP_API_SERVER")

try:
    client = MailchimpMarketing.Client()
    client.set_config({
        "api_key": api_key,
        "server": api_server
    })

    response = client.lists.get_all_lists()
    print(response)
except ApiClientError as error:
    print("Error: {}".format(error.text))
```
You should get a JSON like the following:
```json
{
  'lists':
    [
      {
        'id': '1864cf729e',
        'web_id': 1083513,
        'name': 'The Unjournal'
      },
    ]
}
```
You may realize that `web_id` corresponds to the `segment_list_id` you get on the MailChimp web UI. For some reason, MC doesn't allow the API to work using the UI ID, which means you actually have to use the `id` you just got on the json, rather than the `web_id`.