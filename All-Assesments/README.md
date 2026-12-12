# University Assessments (Juniors ke liye)

Is repo mein hamare Lab OEL, Final Lab aur Quiz ke tasks hain, taake juniors ko andaza ho ke kis teacher ke paas kya aata hai.

> Reference ke liye use karo, copy-paste mat karo. Teacher aur task har semester badal sakte hain.

## Folder structure

```
All-Assesments/
└── Section-B/
    └── <Subject>/
        ├── Lab <Teacher Name>/
        │   ├── OEL.txt          (Open Ended Lab)
        │   └── FinalLab.txt     (Final Lab; code ho to .sh, .py wagera bhi)
        └── Theory <Teacher Name>/
            └── Quiz.txt
```

Order simple hai: **Section → Subject → Lab ya Theory (teacher ke naam ke saath) → files**

## Abhi kya available hai (Section B)

### CCN

| Teacher | Assessment | Kya tha |
|---|---|---|
| Lab: Miss Aminah | [OEL](Section-B/CCN/Lab%20Miss%20Aminah/OEL.txt) | Task bana kar le jana tha, us ki evaluation hui thi |
| Lab: Miss Aminah | Final Lab | Details abhi add nahi hui |
| Theory: Sir Sheraz | [Quiz](Section-B/CCN/Theory%20Sir%20Sheraz/Quiz.txt) | 10 nodes par Dijkstra Algorithm; roll number ka aakhri digit aap ka source node tha |

### Operating System

| Teacher | Assessment | Kya tha |
|---|---|---|
| Lab: Miss Naveera | [Final Lab script](Section-B/Operating%20System/Lab%20Miss%20Naveera/FinalLab.sh) | Second batch ko code diya gaya tha: errors dhoondh kar run karna tha, logic wahi rakhni thi |
| Lab: Miss Naveera | [Test users](Section-B/Operating%20System/Lab%20Miss%20Naveera/FinalLab_users.txt) | Script test karne ke liye usernames |
| Lab: Miss Naveera | OEL | Details abhi add nahi hui |

**Final Lab script kya karti hai:** diye gaye har username ko check karti hai. User mojood ho to us ka UID aur shell print karti hai, warna error dikhati hai. Exit code missing users ki ginti hota hai.

Run karne ke liye (Linux ya WSL), us folder ke andar:

```bash
bash FinalLab.sh $(tr -d '\r' < FinalLab_users.txt)
```

## Apna assessment add karna

Aap bhi apne juniors ke liye add karo:

1. `Section-B` (ya apne section ka naya folder, e.g. `Section-A`) kholo.
2. Subject ka folder banao ya existing use karo, e.g. `Operating System`.
3. Andar `Lab <Teacher Name>` ya `Theory <Teacher Name>` folder banao, e.g. `Lab Miss Naveera`.
4. File ka naam assessment ke mutabiq rakho: `OEL.txt`, `FinalLab.txt`, `Quiz.txt`, `Mid.txt`.
5. File ke andar likho ke task kya tha, evaluation kaise hui, aur koi tip ho to wo bhi. Code ho to saath mein file daal do.
6. Upar wali table mein apni entry add karo.

Note: Git khali folder save nahi karta, is liye folder mein kam se kam ek file zaroor rakho.
