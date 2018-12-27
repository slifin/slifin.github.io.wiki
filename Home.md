┌──────────────────────┐┌─────────────────────┐┌────────────────────────┐┌─────────────────────────┐
│Instances             ││Schedules            ││Occurrences             ││Appointments             │
├──────────────────────┤├─────────────────────┤├────────────────────────┤├─────────────────────────┤
│   An instance is a   ││   A schedule is a   ││  An occurrence is the  ││ Appointments is a term  │
│  meeting between a   ││ pattern for future  ││  term we're using to   ││    used to describe     │
│client and many carers││  occurrences,  the  ││      describe the      ││Instances and Occurrences│
│       or none        ││ important parts of  ││ intersection between a ││ layered on top of each  │
│                      ││   the pattern are   ││  schedule and a date   ││other in such a way that │
│    We store these    ││                     ││         range          ││ instances override any  │
│   instances in the   ││    - Start Date     ││                        ││  occurrences (if they   │
│`appointment_instances││     - End Date      ││   It's similar to a    ││         exist)          │
│       ` table        ││       - Days        ││projection, where we say││                         │
│                      ││       - Weeks       ││  given these schedule  ││                         │
│    We should have    ││                     ││ patterns and this date ││                         │
│ instances for every  ││                     ││ what are the projected ││                         │
│   appointment that   ││                     ││     appointments?      ││                         │
│  exists in the past  ││                     ││                        ││                         │
└──────────────────────┘└─────────────────────┘└────────────────────────┘└─────────────────────────┘