# 


# В коде это выглядит, как:
```c
static struct page * travel_to_page_table(struct task_struct *task,
					  unsigned long address) {
    struct page *page = NULL;
    struct mm_struct *mm = task->mm;

    //pdg_t pgd;
    //pgd = mm -> pgd;

    //ищем указатель на Page Global Directory
    pgd_t * pgd;
    pgd = pgd_offset(mm, address);
    //проверяем на exist, present and accessed для pgd
    if (pgd_none(*pgd) || pgd_bad(*pgd)) {
        return page;
    }
        goto out;
    printk(KERN_NOTICE "\tValid pgd");

    //ищем указатель на Page Upper Directory
    pud_t * pud;
    pud = pud_offset(pgd, address);
    if (pud_none(*pud) || pud_bad(*pud)) {
        return page;
    }
    printk(KERN_NOTICE "\tValid pud");

    //ищем указатель на Page Middle Directory
    pmd_t * pmd;
    pmd = pmd_offset(pud, address);
    if (pmd_none(*pmd) || pmd_bad(*pmd)) {
        return page;
    }
    printk(KERN_NOTICE "\tValid pmd");

    //ищем указатель на Page Table Entries
    pte_t * ptep, pte;
    ptep = pte_offset_map(pmd, address);
    if (!ptep) {
        return page;
    }
    pte = *ptep;

    page = pte_page(pte);
    if (page)
        printk(KERN_INFO "\tPage frame struct is %p", page);

    pte_unmap(ptep);

    return page;
}
```