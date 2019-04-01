# 
Для того, что бы для заданного task_struct найти все page в физической памяти необходимо:
Переберая адресы у task_struct -> mm_struct -> vm_area_struct c шагом (пока не понял какой) для каждого найти соответствующею страницу.

Для того, что бы смапить виртуальный адресс с физической страницей, нужно пойти по page_table.
Делается это в 4 этапа:

1. Находим Page Global Directory (указатель можно получить с помощью функции pgd_offset());
2. Находим Page Upper Directory (указатель можно получить с помощью функции pud_offset());
3. Находим Page Middle Directory (указатель можно получить с помощью функции pmd_offset());
4. Находим Page Table Entry (указатель можно получить с помощью функции pte_offset_map()).

Потом заименовываем последний указатель. Получили нужную нам страницу.

# В коде это выглядит, как:
```c
static struct page * travel_to_page_table(struct vm_area_struct *mmap,
					  unsigned long address) {
    struct page *page = NULL;
    struct mm_struct *mm = mmap->mm;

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

void find_pages(struct task_struct *task) {
    struct mm_struct *mm = task->mm;
    struct vm_area_struct *mmap = mm->mmap;
    unsigned long start = mmap->vm_start;
    unsigned long end = mmap->vm_end;
    unsigned long next;

    struct page *page = NULL;

    do {
        page = travel_to_page_table(mmap, start);
        next = start + step?; //я не понял как вычислить вот этот шаг
    } while (start = next, start < end);
}

```