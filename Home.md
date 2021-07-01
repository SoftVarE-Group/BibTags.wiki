## DOs
- 

## DON'Ts
- Edit `literature-cleaned.bib`. This is a generated file. It is generated from literature cleaned with [MibTeX](). After you changed `literature.bib`, you can update `literature-cleaned.bib` by running `clean.sh` / `clean.bat`.

## POLICIES
- If a journal does not have an official abbreviation of letters only we still use our custom abbreviation for MYshort.bib. For example, the _Journal on Software Maintenance: Research and Practice_ should be abbreviated _J. Softw. Maint: Res. Pract._ but not by its variable name `JSMRP` we invented. Still, we abbreviate it in MYshort with `@String{JSMRP = "JSMRP"}` for consistency.
- If you detect an ill-formed key, please update it. Leave a note that you did so including the previous key such that authors of papers using the old key can quickly find the updated key:
    ```tex
    % formerly known as KAK08
    @inproceedings{KAK:ICSE08,
    	author = {Christian K\"{a}stner and Sven Apel and Martin Kuhlemann},
    	title = {{Granularity in Software Product Lines}},
    	booktitle = ICSE,
    ...
```