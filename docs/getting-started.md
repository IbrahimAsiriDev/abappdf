# Getting started with ABAPpdf

This guide takes you from a fresh install to a PDF printed from your own report, in about 15 minutes.
It is for the classic ABAP edition (SAP GUI). A guide for SAP BTP and ABAP Cloud
([ABAPpdf Cloud](https://github.com/IbrahimAsiriDev/abappdf-cloud)) is coming soon.

You will build a small invoice: an invoice number, a customer name and a table of items.

**You need:** SAP GUI for Windows 7.60 or higher (tested with 7.60) and abapGit in your system.

## 1. Install

1. In SE80 or SE21, create a package, for example `ZABAPPDF` (or `$ABAPPDF` for a local test).
2. Start abapGit, choose **New Online**, enter
   `https://github.com/IbrahimAsiriDev/abappdf` and the package, then **Pull**.
3. Activate all objects. If abapGit shows inactive objects, activate them together from the
   worklist (the classes depend on each other).

**Check before you continue.** The example in this guide uses these objects. Each must exist and be active:

| Object | Check in | Used for |
|---|---|---|
| Table `ZPDF_FORMDB` | SE11 | stores your forms and their versions |
| Class `ZCL_PDF_API` | SE24 | `render_pdf` and `download_pdf`, called by your report in step 6 |
| Class `ZCX_PDF` | SE24 | the error your report catches in step 6 |
| Program `ZABAPPDF_STANDALONE` | SE38 | the designer in step 2 |

## 2. Open the designer

1. Run program `ZABAPPDF_STANDALONE` in SE38 (F8).
2. The form list opens. On the first start in a client, two demo forms are added:
   `ZPDF_FLIGHT_MANIFEST` and `ZPDF_FLIGHT_MANIFEST_AR`.

![The form list with the two demo forms](images/form-list.png)

## 3. Create a form

1. Choose **+ New form**.
2. **Form name**: `ZPDF_HELLO`. **Package**: `$TMP` (or your package). Leave **DDIC structure (optional)** empty. The data structure for this guide is defined locally in your report (step 6), so no DDIC structure is needed.
   **Start with**: *Blank page*.
3. Choose **Create form**. The designer opens with an empty A4 page. The dashed frame is the printable area.

![Create a form: name ZPDF_HELLO, package $TMP, Blank page](images/create-form.png)

![The designer with an empty A4 page](images/blank-page.png)

## 4. Add the objects

To add an object, click it in the **Object library** on the left, then click on the page where it should go.
You can also drag it onto the page. The properties of the selected object are on the right.

1. **Title**: add a **Text** object. Set **Binding / text** to `Invoice No: {{INVOICE_NO}}` and tick **bold**.

![Title text Invoice No: {{INVOICE_NO}} in bold](images/title-text.png)
2. **Customer**: add a **Data field** object below the title. Set **Binding / text** to
   `Customer name: {{CUSTOMER}}`. To hide its frame, open the **Border** tab and set **Line thickness px** to `0`.
   A name in double braces is filled from your data when the PDF is printed.

![Data field Customer name: {{CUSTOMER}} with the Border tab open](images/data-field-border.png)
3. **Items table**: add a **Table** object below the customer. It already has three columns:
   `Description`, `Qty` and `Amount`, a body row with `{{DESCRIPTION}}`, `{{QTY}}` and `{{AMOUNT}}`,
   and a `Total` row.

![The default table](images/table.png)
   Click the table, choose **Row** *Section 1 · body 1*, set **Row source** to `data` and **Data path** to `ITEMS`.
   The body row is now repeated once for each line of `ITEMS`.

![Row Section 1 · body 1 selected](images/table-body-row.png)

![Row source data and Data path ITEMS](images/table-row-source.png)

To change a cell, choose its **Row** and **Column** and edit **Cell text / {{FIELD}}**.

> **Important:** every name in `{{ }}` and every **Data path** must match a component of the ABAP structure you
> print with (see step 6). A typo such as `{{DESCRIPTIO}}` stops the print with
> *Unknown template field: DESCRIPTIO*, and a wrong data path such as `ITEMS2` with
> *Unknown template field in sum: ITEMS2*. The message always names the field to fix.

**Style the table (optional).** Click a cell, then Shift+click another cell to select several.
The banner above the table shows how many are selected, and style changes apply to all of them:
**Background**, **Text colour**, **Bold**, **Font size** and **Padding**. For example, select the three header
cells and set **Background** to a light grey.

![Three header cells selected, background set to grey](images/table-style.png)

**Merge cells (optional).** Click the `Total` cell, Shift+click the empty cell next to it, then right-click and
choose **Merge selected cells**. The merged cell keeps the text of the first cell, so always start with the cell
whose text you want to keep. The `Σ AMOUNT` cell is the total of the `AMOUNT` column (`SUM(AMOUNT)`); keep it
in its own cell.

![Right-click menu with Merge selected cells](images/merge-menu.png)

![Total merged across two columns](images/merged.png)

## 5. Save

Choose **Save version**. Every save is kept as a version; **Versions** shows them and can restore an older one.

Your report always uses the **active** version, which is the last one you saved.

![Saved. Version 0001.](images/saved.png)

## 6. Print it from your own report

1. In SE38, create an executable program `ZPDF_HELLO_PRINT` and paste this code:
   In the attributes, set **Title** to `ABAPpdf: print the ZPDF_HELLO form` and **Type** to *Executable program*.

![Program attributes of ZPDF_HELLO_PRINT](images/report-attributes.png)

```abap
*&---------------------------------------------------------------------*
*& Report ZPDF_HELLO_PRINT
*&---------------------------------------------------------------------*
*& ABAPpdf getting started: prints the form ZPDF_HELLO.
*&---------------------------------------------------------------------*
REPORT zpdf_hello_print.

TABLES sscrfields.

TYPES: BEGIN OF ty_item,
         description TYPE string,
         qty         TYPE string,
         amount      TYPE string,
       END OF ty_item,
       BEGIN OF ty_doc,
         invoice_no TYPE string,
         customer   TYPE string,
         items      TYPE STANDARD TABLE OF ty_item WITH EMPTY KEY,
       END OF ty_doc.

"Selection screen fields. Give them readable labels in
"Goto > Text Elements > Selection Texts:
"  P_INV  = Invoice Number
"  P_CUST = Customer Name
PARAMETERS p_inv  TYPE c LENGTH 20 DEFAULT 'INV-1001' OBLIGATORY.
PARAMETERS p_cust TYPE c LENGTH 40 DEFAULT 'Sample Customer Ltd' LOWER CASE OBLIGATORY.

SELECTION-SCREEN SKIP 1.
SELECTION-SCREEN BEGIN OF LINE.
SELECTION-SCREEN PUSHBUTTON 1(20) b_print USER-COMMAND zprt.
SELECTION-SCREEN PUSHBUTTON 23(20) b_cancel USER-COMMAND zcan.
SELECTION-SCREEN END OF LINE.

CLASS lcl_invoice DEFINITION.
  PUBLIC SECTION.
    CLASS-METHODS print.
ENDCLASS.

CLASS lcl_invoice IMPLEMENTATION.
  METHOD print.
    DATA(ls_doc) = VALUE ty_doc(
      invoice_no = p_inv
      customer   = p_cust
      items      = VALUE #( ( description = 'Consulting' qty = '2' amount = '1200.00' )
                            ( description = 'Travel'     qty = '1' amount = '350.00' ) ) ).
    TRY.
        DATA(lv_pdf) = zcl_pdf_api=>render_pdf(
          iv_form_id = 'ZPDF_HELLO'
          is_data    = ls_doc ).
        zcl_pdf_api=>download_pdf(
          iv_pdf_xstring = lv_pdf
          iv_filename    = 'hello.pdf' ).
        MESSAGE |Invoice { p_inv } printed to hello.pdf| TYPE 'I'.
      CATCH zcx_pdf INTO DATA(lx_pdf).
        MESSAGE lx_pdf->get_text( ) TYPE 'I'.
    ENDTRY.
  ENDMETHOD.
ENDCLASS.

INITIALIZATION.
  b_print = '@0X@Print'.
  b_cancel = '@0W@Cancel'.

AT SELECTION-SCREEN.
  CASE sscrfields-ucomm.
    WHEN 'ZPRT'.
      lcl_invoice=>print( ).
    WHEN 'ZCAN'.
      LEAVE PROGRAM.
  ENDCASE.

START-OF-SELECTION.
  lcl_invoice=>print( ).
```

2. Give the fields readable labels: **Goto > Text Elements > Selection Texts**, then
   `P_INV` = *Invoice Number* and `P_CUST` = *Customer Name*. Activate.
3. Run it (F8). The screen shows the two fields and the buttons **Print** and **Cancel**.

![Selection screen with Invoice Number, Customer Name, Print and Cancel](images/report-screen.png)
4. Choose **Print**. SAP GUI asks where to save `hello.pdf`; a message confirms the print.
   Open the file to see your invoice.

![Save PDF dialog with file name hello](images/save-dialog.png)

The printed invoice:

![The printed invoice hello.pdf](images/result-pdf.png)

> **Note:** the structure `ty_doc` (with the item table `ty_item`) is a **local type inside the report**, declared with `TYPES`. You do not need to create anything in SE11. Any structure works, local or DDIC, as long as its component names match the names in the form.

How the data reaches the form:

| In your structure | In the form |
|---|---|
| `ls_doc-invoice_no` (from `p_inv`) | `{{INVOICE_NO}}` |
| `ls_doc-customer` (from `p_cust`) | `{{CUSTOMER}}` |
| table `ls_doc-items` | row with **Data path** `ITEMS` |
| `items-description` in each line | `{{DESCRIPTION}}` inside that row |

Names are not case-sensitive. Replace the fixed values with a `SELECT` from your own tables, and the same form
prints real documents. A complete example with real data is `ZABAPPDF_DEMO_FLIGHTS`.

## Troubleshooting

**The report says the form does not exist or has no template.**
Save the form with **Save version** first. Check that the form name in `iv_form_id` is the same as in the designer.

**"Unknown template field: DESCRIPTIO" (or another name).**
A name in `{{ }}` has no matching component in your structure, usually a typo. Here the cell says
`{{DESCRIPTIO}}` but the component is `description`. Correct the name in the form or in the structure.

![Cell text {{DESCRIPTIO}} with a typo](images/error-typo-cell.png)

![Unknown template field: DESCRIPTIO](images/error-unknown-field.png)

**"Unknown template field in sum: ITEMS2" (or another name).**
The **Data path** of the table row is not a component of your structure. Use the same name in both places:
`ITEMS` in the form needs a table component `items` in your structure.

![Unknown template field in sum: ITEMS2](images/error-data-path.png)

**A field is empty in the PDF.**
The name matches (otherwise you get *Unknown template field*), but the component has no value. Check that your
report fills it, for example `customer = p_cust`. For a table, check that the internal table has lines.

**The flight demo prints sample data, not real flights.**
The flight tables are empty. Run `SAPBC_DATA_GENERATOR` once, then run `ZABAPPDF_DEMO_FLIGHTS` again.

**Activation errors after the pull.**
Activate all inactive objects together, not one by one. If an error remains, pull again and check that every
object of the repository is in the package.

**An image is a grey box in the PDF.**
Choose the image file again in the image properties. JPEG and PNG print; other formats are converted
when you upload them.

Still stuck? Open an [issue](https://github.com/IbrahimAsiriDev/abappdf/issues) with a screenshot and the
message you see.
