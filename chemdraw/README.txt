ChemDraw files for the Substitution, Elimination, EAS and Alkene notes
=====================================================================

What these are
  21 editable .cdxml files made with the cdxml-toolkit (ChemDraw skill).
  Open them in ChemDraw (File > Open). Structures come from PubChem name
  lookups or are derived from those structures with RDKit.

Read this first
  - They were NOT opened in ChemDraw. ChemDraw cannot run in the place where
    they were made, so there is no ChemDraw-rendered picture of any of them.
    Treat them as unrendered drafts: layout may need a nudge when you open them.
  - The toolkit's own checks passed for the schemes and grids (valid structures,
    no overlaps). By-product warnings are expected: many schemes leave out
    water, HBr, HCl and similar by-products on purpose.
  - The pictures on the web page are NOT ChemDraw renders. They are drawn with
    RDKit in ACS 1996 style (monochrome skeletal formulas).

Files
  Mechanisms (curved arrows, heavy-atom steps only)
    mech_sn2.cdxml              SN2: full one-step displacement. The toolkit's
                                lint flags one arrow that runs through a
                                fragment; move that arrow by hand if it bothers you.
    mech_sn1.cdxml              SN1: steps 1 and 2 only (ionisation, then attack
                                on the cation). The final proton loss is missing.
    mech_aldol_step2.cdxml      Aldol: only the C-C bond-forming step (enolate
                                attacks the aldehyde). Enolate formation and
                                protonation are missing.
    mech_epoxide_step2.cdxml    Acid-promoted epoxide opening: only the backside
                                attack by methanol. Protonation and deprotonation
                                are missing.
  Why proton transfers are missing: the toolkit drops explicit hydrogens, so an
  arrow that starts or ends on an H cannot be drawn faithfully. Draw those by hand.

  Reaction schemes
    rxn_sn2, rxn_nitration, rxn_bromination, rxn_sulfonation, rxn_fc_alkyl,
    rxn_fc_acyl, rxn_fischer, rxn_redam, rxn_aldol, rxn_wittig, rxn_pinacol,
    rxn_alkene_toolbox (propene with six reagent sets)

  Structure grids
    grid_nucleophiles, grid_leaving, grid_halides, grid_alkenes, grid_eas
