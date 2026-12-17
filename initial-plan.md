# Clockout
## Description
This is an application for managing temp/contract work for multiple clients. I am currently doing home rennovation work for multiple friends and family members with agreements of various hourly rates. My current setup for tracking my hours is a spreadsheet, which is becoming untenable for organization. I tried other existing apps like clockify, but they didn't seem to suit my personal situation very well, and they lock a lot of features behind a paywall, so I decided to build it myself. I have an old computer that I'm planning to repurpose as the server for both backend and front end, so I can run the whole thing locally, probably via docker containers on proxmox or something similar.

## Main features
    ### Clock in/out with my phone.
    I would like to be able to clock in and out of a job with a quick job select then tap from my phone. A description of what work I'm doing that day should be optional. When logging hours, we can keep the exact time for records, but a time rounded to the nearest 15 minute interval should be stored and used for the actual reporting and calculating the total money earned for the day.
    
    ### Multiple Clients
    Have multiple clients with their own hourly rate. Hours worked, as well as expenses incurred should be linked to a client.
    
    ### Invoices
    Ability to generate an invoice. Create a .pdf file with the hours, totals being charged for those hours, and expenses that need to be covered. When an invoice is generated for a client, all time entries for that client starting from the previous invoice to the newly created one should be marked as invoiced, then marked as paid when I mark the invoice as having been paid.

## Nice to have features
    ### Lists
    The ablity to make a list for tools I'm going to need to make sure I have for the next time I'm visiting the client, and a list for things I need to buy before I go there.

    ### Schedule
    Be able to keep track of when I'm going to be with each client, and possible calendar integration would be nice.