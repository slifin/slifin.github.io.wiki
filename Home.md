```
┌──────────────────┐┌──────────────────┐┌──────────────────┐┌──────────────────┐
│Instances         ││Schedules         ││Occurrences       ││Appointments      │
├──────────────────┤├──────────────────┤├──────────────────┤├──────────────────┤
│ An instance is a ││ A schedule is a  ││ An occurrence is ││Appointments is a │
│meeting between a ││pattern for future││  the term we're  ││   term used to   │
│ client and many  ││occurrences,  the ││using to describe ││describe Instances│
│  carers or none  ││important parts of││ the intersection ││ and Occurrences  │
│                  ││ the pattern are  ││between a schedule││layered on top of │
│  We store these  ││                  ││ and a date range ││each other in such│
│ instances in the ││   - Start Date   ││                  ││    a way that    │
│appointment_instan││    - End Date    ││It's similar to a ││instances override│
│    ces table     ││      - Days      ││projection, where ││ any occurrences  │
│                  ││     - Weeks      ││we say given these││ (if they exist)  │
│                  ││                  ││schedule patterns ││                  │
│                  ││                  ││and this date what││                  │
│                  ││                  ││are the projected ││                  │
│                  ││                  ││  appointments?   ││                  │
└──────────────────┘└──────────────────┘└──────────────────┘└──────────────────┘


```