```
┌──────────────────────┐┌─────────────────────┐┌────────────────────────┐┌────────────────────────┐
│Instances             ││Schedules            ││Occurrences             ││Appointments            │
├──────────────────────┤├─────────────────────┤├────────────────────────┤├────────────────────────┤
│   An instance is a   ││   A schedule is a   ││  An occurrence is the  ││ Appointments is a term │
│  meeting between a   ││ pattern for future  ││  term we're using to   ││    used to describe    │
│client and many carers││  occurrences,  the  ││      describe the      ││     Instances and      │
│       or none        ││ important parts of  ││ intersection between a ││ Occurrences layered on │
│                      ││   the pattern are   ││  schedule and a date   ││  top of each other in  │
│    We store these    ││                     ││         range          ││    such a way that     │
│   instances in the   ││    - Start Date     ││                        ││ instances override any │
│appointment_instances ││     - End Date      ││   It's similar to a    ││  occurrences (if they  │
│        table         ││       - Days        ││projection, where we say││         exist)         │
│                      ││       - Weeks       ││  given these schedule  ││                        │
│    We should have    ││                     ││ patterns and this date ││                        │
│ instances for every  ││                     ││ what are the projected ││                        │
│   appointment that   ││                     ││     appointments?      ││                        │
│  exists in the past  ││                     ││                        ││                        │
└──────────────────────┘└─────────────────────┘└────────────────────────┘└────────────────────────┘

┌───────────────────────────────────────────────────────────────────────────────────┐
│                                                                                   │
│                                                                                   │
│                                                                                   │
│                                                                                   │
│                                                                                   │
│                                                                                   │
└───────────────────────────────────────────────────────────────────────────────────┘

```