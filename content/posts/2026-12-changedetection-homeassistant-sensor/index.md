---
date: '2026-12-19'
title: 'Home Assistant sensor through ChangeDetection.io'
summary: 'Grab data behind login pages and use it in Home Assistant.'
tags:
    - Home Assistant
cover:
    image: cover.png
---

## Introduction

My electricity provider  (Alpiq) displays my current electricity tariff only inside its customer area. It does not offer a useful API, so I used to log in every so often, compare the values, and update two number helpers in Home Assistant manually.

My rates are for an off-peak-hours contract, and keeping them in sync matters: the values feed directly into Home Assistant's energy dashboard. I now use a self-hosted [ChangeDetection.io](https://changedetection.io/) instance to check the provider's page for me. When it detects a change, it sends the result to Home Assistant through a webhook, which updates the number helpers and notifies my phone.

This is numbers I am now able the fetch automatically from my constomer area.

![](images/alpiq-price.png)

In this post I will describe the setup so you too can grab data  in authenticated pages and use them in Home Assistant.

## Configure ChangeDetection

First, [install ChangeDetection](https://github.com/dgtlmoon/changedetection.io#installation). It is important to include the Sock Puppet Browser: it behaves like a real browser, allowing the customer portal to execute JavaScript and let ChangeDetection fill in the login form.

Here is a Docker Compose setup that runs both services and connects them together.

```yaml
services:
  changedetection:
    image: ghcr.io/dgtlmoon/changedetection.io
    container_name: changedetection
    hostname: changedetection
    volumes:
      - data:/datastore
    environment:
      - PLAYWRIGHT_DRIVER_URL=ws://sockpuppet:3000
      - ALLOW_IANA_RESTRICTED_ADDRESSES=true
    ports:
      - 5000:5000
    depends_on:
      sockpuppet:
        condition: service_started
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true

  sockpuppet:
    container_name: changedetection_sockpuppet
    image: dgtlmoon/sockpuppetbrowser:latest
    cap_add:
      - SYS_ADMIN
    environment:
      - SCREEN_WIDTH=1920
      - SCREEN_HEIGHT=1024
      - SCREEN_DEPTH=16
      - MAX_CONCURRENT_CHROME_PROCESSES=10
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges=true

volumes:
  data:
```

### Add a new watch

Once ChangeDetection is running, add a new watch pointing to the consumer portal URL and open its settings. The default request and filter behavior is not enough for a login-protected page.

### Configure navigation

On the "Request" tab, select the "Playwright" fetch method. Playwright makes ChangeDetection use a real browser session instead of a plain HTTP request.

![](images/cdio-fetch-setting.png)

The next step is the most hands-on part: teach ChangeDetection how to authenticate and reach the page containing the tariff. In the "Browser Steps" tab, add navigation actions that run before each check. You can click elements in the live preview, then configure their details in the panel on the right.

My sequence is:

1. Fill the username field
2. Fill the password field
3. Click on the login button
4. Wait for the portal to finish logging in
5. Navigate to the page that displays the tariffs
6. Wait again, because the page takes some time to render
7. Remove the cookies banner, if it gets in the way

![](images/cdio-browser-steps.png)

### Filters

Filters tell ChangeDetection which part of the page to care about. The "Visual Filter Selector" tab is convenient for finding an element, but the "Filters & Triggers" tab is more flexible when you want a precise and reusable rule.

In my case, both tariff values are inside HTML elements with the `new-kwh-price` CSS class, so I set "CSS/JSONPath/JQ/XPath Filters" to `.new-kwh-price`.

I only want to keep the numerical values, so I set "Extract text" to `/Soit (\d+,\d+) TTC/`. This reduces the extracted text to the two prices rather than the surrounding French label.

Use "Activate preview" to test the filters against the latest fetched page. In my case, the result contains one number per line, first the off-peak then the peak tariff.

![](images/cdio-content.png)

The preview makes it easy to confirm that the watcher will only report meaningful price changes.

### Notifications

In "Notifications", we tell ChangeDetection to call a webhook in Home Assistant whenever the watcher's result changes.

Search for the "webhook / API" notification service and set the URL to your Home Assistant webhook, for example `http://<ha-ip>/api/webhook/cdio-alpiq`. The final part of the URL is the webhook ID in Home Assistant.

Also open "Customise notifications" and change the "Notification Body" to:
```
{ 
    "title": {{watch_title|tojson}}, 
    "content": {{current_snapshot|tojson}}
}
```

## Configure Home Assistant

In Home Assistant, create a new automation with a webhook trigger and set its webhook ID to `cdio-alpiq`.

The automation first parses the webhook body and extracts the two prices into a variable. It then updates the corresponding number helpers and sends a notification to my phone.

This is the complete automation:

```yaml
alias: ChangeDetection Alpiq
mode: single
triggers:
  - trigger: webhook
    allowed_methods:
      - POST
    local_only: true
    webhook_id: cdio-alpiq
actions:
  - variables:
      prices: |-
        {% set raw = trigger.json.content | default('') %} {{ raw | regex_findall('([0-9]+[.,][0-9]+)') }}
  - variables:
      price_hc: |-
        {{ prices[0] | replace(',', '.') | float }}
      price_hp: |-
        {{ prices[1] | replace(',', '.') | float }}
  - action: input_number.set_value
    target:
      entity_id: input_number.prix_alpiq_hc
    data:
      value: "{{ price_hc }}"
  - action: input_number.set_value
    target:
      entity_id: input_number.prix_alpiq_hp
    data:
      value: "{{ price_hp }}"
  - action: notify.mobile_app_pixel_11
    data:
      message: |-
        HC: {{ price_hc }}€
        HP: {{ price_hp }}€
      title: Alpiq
```

The number helpers are now available anywhere in Home Assistant. I use them in the Energy dashboard to configure the kWh price attached to my consumption sensor, so my estimated cost stays up to date without adding a custom integration or visiting the provider's portal.
