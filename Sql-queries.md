# Sql queriers needed

# Yatra Search
## Any devotee who is part of any of the programs of the yatra
   - Input - search term
   - Input - yatra id
### Assuming that yatra attribute of devotee is valid
```
    Select D.* From devotee D where yatra_id = <yatra_id>
    and legal_name like '%<search_term>%';
```
### Assuming that yatra of a devotee is figured out from program
```
    select D.* From devotee D
    inner join program_assignment PA on D.id = PA.attendee_id
    inner join program P on PA.program_id = P.id and P.parent_yatra_id = <yatra_id>
    where D.legal_name like '%<search_term>%';
```

## Mentors of the programs in the yatra
   - Input - yatra id
### Sql
```
    select * from devotee D
    inner join program P on D.id = P.mentor_id and P.parent_yatra_id = <yatra_id>
    where D.legal_name like '%<search_term>%';
```

## Yatra admin

# Program Search for adding participant
## Any devotee part of the yatra (based on input program id)
## Any devotee part of my capture contact list
   - Input - search term
   - Input - captured_by_id
### sql
```
    select D.* From devotee D
    inner join capture_contact CC on CC.captured_devotee = D.id and CC.captured_by = <captured_by_id>
    where D.legal_name like '%<search_term>%';
```

## setting a flag if he is already part of this program (input of program id will be supplied)
   - Input - program_id
   - doesn't need an sql query or maybe it does, wait let's check once
### complicated sql - this will give us multiple entries against each devotee - better to aggregate at service layer otherwise query becomes complex and slow
```
    select D.*, PA.program_id From devotee D
    inner join capture_contact CC on CC.captured_devotee = D.id and CC.captured_by = <captured_by_id>
    left join program_assignment PA on PA.attendee_id = D.id
    where D.legal_name like '%<search_term>%';
```

# Program Search for marking attendance
## Any devotee part of the program
   - Input - program_id
   - Input - search_term
### sql
```
    select D.* from devotee D
    inner join program_assignment PA on PA.attendee_id = D.id and PA.program_id = <program_id>
    where D.legal_name like '%<search_term>%';
```

## setting a flag if he is already part of this program (input of program id will be supplied)
   - Input - program_id
   - Input - search_term

### sql
## Search within my captured list
   - Input - program_id
   - Input - search_term
   - Input - captured_by_id
### sql
```
    select D.* from devotee D
    inner join program_assignment PA on PA.attendee_id = D.id and PA.program_id = <program_id>
    inner join captured_contact on CC.captured_devotee = D.id and CC.captured_by = <captured_by_id>;
```