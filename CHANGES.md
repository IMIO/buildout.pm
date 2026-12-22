# Changelog

## 4.2.36rc7 (2026-12-22)

- Products.PloneMeeting 4.2.29rc25
    - Keep fields `MeetingItem.meetingManagersNotes`, `MeetingItem.meetingManagersNotesSuite`,
      `MeetingItem.meetingManagersNotesEnd`, `MeetingItem.pollTypeObservations` and
      `MeetingItem.itemInitiator` when an item is created from an item template
      (added to `config.EXTRA_COPIED_FIELDS_FROM_ITEM_TEMPLATE`).
    - Added item mail notification `itemValidated` to warn `MeetingManagers` when an
      item has been validated.  It is not sent when an item is sent back to `validated`
      (removed from a meeting for example) or automatically validated (recurring items
      and duplicated items).
      Mail notification `lateItem` is now managed together with `itemValidated`
      in `MeetingItem._sendItemValidatedMailIfRelevant` (was in
      `MeetingItemWorkflowActions.doValidate`), when both are enabled, only `lateItem`
      is sent for a late item.
- imio.pm.locales 4.2.34rc16
    - Added msgids `event_item_validated`, `itemValidated_mail_subject` and
      `itemValidated_mail_body` in `PloneMeeting` domain.

## 4.2.36rc7 (2026-12-21)

- imio.migrator 1.40.1
    - Added parameter `update_metadata=False` to `Migrator.reindexIndexesFor`,
      passed to `portal_catalog.reindexObject`.

## 4.2.36rc7 (2026-12-17)

- Products.PloneMeeting 4.2.29rc24
    - The upgrade step to `4218.1` runs upgrade steps `4217` to `4217.5` (`4217.5` was missing)
      and `Migrate_To_4218._configureExtraAllowedContentForCKeditor` only when the upgrade
      starts from `4218`, a site upgraded from a lower version just ran them.
    - Fixed test `test_pm_CssTransformsSearchableText` when `itemcreated` item
      validation level is disabled in `meetingConfig2` (`Products.MeetingLiege`),
      restricted power observers access the item in the item WF initial state.

## 4.2.35.7 (2026-12-16)

- Override Plone 4.3.20 pins of `requests` (2.18.4), `urllib3` (1.22), `idna` (2.6)
  and `certifi` (2018.11.29) with the last versions supporting Python 2.7.
- Removed duplicate pins of `zc.monitor`, `zc.z3monitor`, `zc.ngi`, `Products.ZNagios`,
  `psutil` and `isotoma.recipe.facts` in `versions.cfg`, `zc.ngi` is now `2.1.0`
  (the duplicate `2.0.1` pin was the one used).
- Use branch `1.x` for `collective.behavior.talcondition`, `collective.contact.core`,
  `collective.contact.plonegroup`, `collective.contact.widget`, `collective.dms.scanbehavior`,
  `collective.js.tooltipster` and `imio.history`, branch `2.x` for `imio.annex`
  and branch `0.x` for `collective.compoundcriterion` in `sources.cfg`.
- Do not use sources for `collective.behavior.internalnumber`, `collective.compoundcriterion`
  and `collective.messagesviewlet` in `dev.cfg`, released eggs are used.
- Use buildout eggs in the `test` part of `dev.cfg` (the Plone hotfixes are tested too)
  and removed the empty `[sources]` section from `communes-dev.cfg`.
- Added scripts `update_advice_confidentiality.py`, `update_annex_confidentiality.py`,
  `update_labels_access_cache.py` and `update_personal_labels.py` to run heavy
  `MeetingConfig` actions (PM-4456).
- Script `add_holidays.py` adds 2027 holidays, using `Migrator.updateHolidays`.
- Products.PloneMeeting 4.2.28.25
    - Registered `download-elements-annexes-batch-action` (`PMDownloadElementsAnnexesBatchActionForm`
      based on `imio.annex` `DownloadElementsAnnexesBatchActionForm`) on items dashboards,
      meeting view and meetings dashboards to download annexes of selected elements as a Zip file.
      Annexes to download are selected in a list of the annexes of selected elements
      (annexes and decision annexes for items), for items, this list is coherent with
      the faceted `Annexes` and `Annex types` filters (received in the batch action referer),
      see vocabulary `Products.PloneMeeting.vocabularies.download_annexes_vocabulary`,
      displayed item title is prepended with the item number when item is in a meeting.
      Added `browser.annexes._filters_from_criteria` and `browser.annexes._filters_from_referer`.
      Annex filenames are prefixed by the element name or, with `annexes_by_folder`,
      stored in a folder named after the element.  Element name is the item title, prepended
      with the item number when item is in a meeting, or for a meeting, only the meeting date
      in an orderable way (`2026-03-12 20h00`).
      It is available when `download-annexes` is selected in
      `MeetingConfig.enabledAnnexesBatchActions`.
      Requires `imio.annex` with `DownloadElementsAnnexesBatchActionForm` (2.28.0+).
    - Moved the `imio.annex` orderable checkbox widget (`orderable_checkbox_widget`)
      CSS to `plonetheme.imioapps`.
      Requires `plonetheme.imioapps` with orderable checkbox widget CSS (2.67+).
    - `GenerablePODTemplatesVocabulary` (POD templates in the item export PDF form)
      now returns a term by POD template and available output format (among `output_formats`,
      every available formats if empty), term token is `pod_template_uid__output_format`
      (separator `config.POD_TEMPLATE_TOKEN_SEPARATOR`) and term title is the format icon
      followed by the POD template title, that is now HTML escaped.
      `ItemExportPDFForm._elements_content` generates the POD template in the output
      format of the selected token.
    - Replaced `PMCheckBoxFieldWidget` by `OrderableCheckBoxFieldWidget` from `imio.annex`
      (moved there so it is reusable), removed `Products.PloneMeeting.widgets.pm_checkbox`.
      CSS classes `pm_checkbox_widget` and `pm-checkbox-description` are renamed to
      `orderable_checkbox_widget` and `orderable-checkbox-description`.
      Requires `imio.annex` with `OrderableCheckBoxFieldWidget` (2.28.0+).
    - `ItemExportPDFForm` now inherits from `imio.annex.browser.views.ExportPDFForm`
      (moved there so it is reusable), it is now possible to export `Two-sided`.
      `ItemDuplicationContainedAnnexesVocabulary` and `ItemExportPDFElementsVocabulary`
      now inherit from `imio.annex.vocabularies.ContainedAnnexesVocabulary` and
      `imio.annex.vocabularies.ExportPDFElementsVocabulary`, removed
      `BaseContainedAnnexesVocabulary` and `IItemExportPDF` schema.
      The ` [PDF required]` suffix of `ItemDuplicationContainedAnnexesVocabulary`
      terms is now translated in the `imio.annex` domain.
    - Added faceted filter `Annex types` (`c33`) on items dashboards, with
      selectable `and/or` operator (`or` by default). It may be combined with the `Annexes` filter
      (`c20`) that now uses the `combined__annexes_index`, so it is possible to
      search for example items having annexes of a given type to sign.
      When filtering, only annexes of selected types are displayed in the dashboard.
      The `annexes_index` now also contains annex type uids (category and
      subcategory) and combined `annex_type_uid__attr_value` values.
      Event `on_annex_added` (formerly `onAnnexAdded`) is now triggered on
      `ICategorizedElementUpdatedEvent` so `categorized_elements` is up to date.
      Added upgrade step to `4217.4` that updates faceted filters and reindexes
      `annexes_index` for items having annexes.
    - Fixed annexes displayed in dashboards when filtering on annexes `to sign`,
      signed annexes were also displayed.
    - Adapted `MeetingItem.validate_category` and `MeetingItem.validate_classifier`
      to check that the selected `proposingGroup` is among the
      `MeetingCategory.using_groups` when defined (not checked for real Managers).
    - Fixed `MeetingItem.listMeetingsAcceptingItems` when meeting title contains
      special characters (month name or meeting category id) and is no more
      a meeting accepting items.
    - Add 2027 holidays in profile.
    - Added batch action `UpdateProposingGroupBatchActionForm` to update the
      `proposingGroup` (or `proposingGroupWithGroupInCharge` when used) of
      selected items, only available to real `Managers` on items dashboards.
      Selected items must have the same `proposingGroup`.
      Updated items are not considered modified (modification date is kept),
      added parameter `notify_modified=True` to `MeetingItem._update_after_edit`.
    - Adapted `Migrator.updateHolidays` to be able to pass arbitrary new holiday
      values so it can be called directly from the `add_holidays.py` script.
    - Hide fields `MeetingItem.copyGroups`, `MeetingItem.restrictedCopyGroups` and
      `MeetingItem.selectableAdvisers` if it is empty, it can be the case when the
      functionality is enabled but we are only using auto values.
    - Hide batch action `UpdateCopyGroupsBatchActionForm` when
      `MeetingConfig.selectableCopyGroups` is empty, it is the case when copy groups
      are only set automatically (`organization.as_copy_group_on`).
    - Added batch action `UpdateRestrictedCopyGroupsBatchActionForm` to update the
      `restrictedCopyGroups` of selected items, only available to `MeetingManagers`.
      Factorized it with `UpdateCopyGroupsBatchActionForm` in
      `BaseUpdateCopyGroupsBatchActionForm`, the copy groups batch action now only
      proposes `MeetingConfig.selectableCopyGroups` (no more selectable restricted
      copy groups).
    - Fixed bug where it was not possible to remove a not used `category` if a
      `classifier` with same `id` was used.
    - Disable `webspellchecker` in datagrid inputs (mainly used in `MeetingConfig`).
      Migration step `Migrate_To_4217_4._updateWSCDisableAutosearchIn` applies it to existing sites.
    - Added parameter `check_is_privacy_viewable=True` to `MeetingItem.show_field`
      so when using `MeetingConfig.restrictAccessToSecretItems`, the field is not
      viewable when rendered in a POD template or other indirect access.
    - Fix check `scan_id` in migration to 4210.
    - Added workflow adaptation `no_meeting` that removes item states in which
      an item is linked to a meeting (every states of the base `meetingitem_workflow`
      except `validated`), the item workflow ends at `validated`.
      The meeting workflow does not have any state nor transition.
      It may only be selected together with wfAdaptations defined in
      `MeetingConfig.noMeetingCompatibleWFAdaptations` and may not be selected
      if a meeting exists or if removed item states/transitions or any meeting
      state/transition is used in the config.
      The `meeting_remove_global_access` wfAdaptation can not be used together with
      `no_meeting`, it is now enabled only when `MeetingConfig.usingGroups` is defined
      and `no_meeting` is not used (managed by `MeetingConfig._update_meeting_remove_mog_wfa`
      called by `setUsingGroups` and `setWorkflowAdaptations`), so it is disabled when
      enabling `no_meeting` and enabled again when disabling `no_meeting`.
      Added helpers `model.adaptations.remove_states` and
      `model.adaptations.get_no_meeting_removed_item_states`.
      Added parameters `check_item_wf_attrs=True` and `check_meeting_wf_attrs=True`
      to `MeetingConfig._check_wf_used_in_config`.
      When using `no_meeting`, meeting related searches (`searches_meetings` and
      `searches_decisions`) are not displayed in `portlet_plonemeeting`.
      Added `MeetingConfig.is_using_meetings` and `config.MEETING_SEARCHES_FOLDER_IDS`.
      When using `no_meeting`, the meeting portal_type is `global_allow=False`
      so a `Meeting` can not be added.
      When using `no_meeting`, field `MeetingItem.preferredMeeting` is hidden on item
      edit and view forms and the meeting the item is presented in and the
      assembly and signatures are not shown on the item view,
      added `MeetingItem.show_preferred_meeting`.
      When using `no_meeting`, `MeetingConfig.getTransitionsForPresentingAnItem`
      does not return the `present` transition and
      `MeetingConfig.get_transitions_to_close_a_meeting` returns an empty list.
    - Fixed `tal_condition` of searches `searchitemstocorrect` (wrong syntax and use
      of `set` that is not available in restricted python, use `utils.set`) and
      `searchcorrecteditems` (wrong syntax) defined in `MeetingConfig._searchesInfo`.
      Added test `test_pm_SearchesTALCondition` checking syntax of every searches
      `tal_condition` and that it may be evaluated.
    - Fixed `MeetingConfig._check_wf_used_in_config` that failed to compute the
      error message when a removed transition was used in `mailItemEvents` or
      `mailMeetingEvents` (values like `item_state_changed_accept`).
      State fields now compare the complete state id (`accepted` no more matches
      `accepted_out_of_meeting`) and do not match transition ids.
      Added `itemRestrictedCopyGroupsStates`, `labelsConfig/edit_states` and
      `labelsConfig/view_states` to `MeetingConfig.ITEM_WF_STATE_ATTRS`, added test
      `test_pm_WFAttrsConstantsComplete` checking WF related attrs constants are complete.
      Fixed `Migrator.update_cfg_wf_attrs` to manage datagridfield columns
      (like `powerObservers/item_states`): multivalued columns are managed like other
      attributes, for single valued columns `to_replace` is applied and rows using
      a value in `to_remove` are removed.
    - Fixed test `test_pm_Validate_workflowAdaptations_removed_return_to_proposing_group_with_before_last_validation`
      to use `_stateMappingFor('proposed_first_level')` to get the before last
      validation state so it works when `proposed` is mapped to another state
      in subproducts (like `Products.MeetingCharleroi`).
    - Fixed random failure of test `test_pm_PMConditionAwareCollectionVocabulary`,
      get the `searchmyitems` term by token instead of relying on terms order that
      is not reliable as collections of different folders have same
      `getObjPositionInParent` and are then sorted on random catalog `rid`.
    - When using `ToolPloneMeeting.advisersConfig.show_advice_on_final_wf_transition`,
      the advice is hidden again when going back from a final WF state if
      `MeetingConfig.defaultAdviceHiddenDuringRedaction` hides it by default.
      This is never done when going from or to the `advice_given` state: with the default
      advice WF (`advice_given` is the only final state), the advice is only hidden when
      it is created, and with a custom advice WF, an advice shown when it reached it's
      final WF state is not hidden again when it is set to `advice_given` because the item
      is in a state where the advice can not be given anymore.
      Added `events._update_advice_hidden_during_redaction`.
    - Renamed `PMConcatenateAnnexesBatchActionForm` to `PMExportPDFBatchActionForm`
      and batch action `concatenate-annexes-batch-action` to `export-pdf-batch-action`,
      based on `imio.annex` `ExportPDFBatchActionForm`.
      Annex types to export are no more selected, annexes to export are selected
      (and ordered) in a list of the annexes of selected items (annexes and decision
      annexes), coherent with the faceted `Annexes` and `Annex types` filters like it
      is the case for `PMDownloadElementsAnnexesBatchActionForm`, see vocabulary
      `Products.PloneMeeting.vocabularies.export_pdf_annexes_vocabulary`, non PDF
      annexes are disabled.  Logic shared with `PMDownloadElementsAnnexesBatchActionForm`
      is in `PMElementsAnnexesMixin`.
      Requires `imio.annex` with `ExportPDFBatchActionForm` (2.29.0+).
    - Adapted JS `itemExportPDF` as the `imio.annex` `ExportPDFForm` button
      `apply_export_pdf` (`Apply`) is renamed to `download_export_pdf` (`Download`),
      the item export PDF popup is closed when clicking on it.
      Requires `imio.annex` with `download_export_pdf` button (2.29.0+).
    - Content anonymized for some power observers using `MeetingConfig.cssTransforms`
      (action `replace`) is no more found by these power observers when searching.
      Words of anonymized content of items and meetings are indexed prefixed by
      `ANONYMIZED_TEXT_PREFIX` (`__anonymized_text_prefix_`) in the `SearchableText`
      and `Description` indexes: while indexing (`utils.anonymized_text_indexing`),
      `TransformTool.convertTo` is monkeypatched (`monkey.py`) to prefix these words
      when HTML is converted to `text/plain`, without using the transforms cache.
      For meetings, this is done by the `collective.dexteritytextindexer` rich text
      field converter `content.meeting.MeetingRichTextIndexFieldConverter`.
      `ZCTextIndex._apply_index` is monkeypatched (`monkey.py`): a query containing
      a term beginning with `_` returns nothing for anybody (`utils.has_underscore_term`)
      so prefixed words can never be searched, and queries of users that may see
      anonymized content (`utils.may_see_anonymized_text`) are completed so every word
      also matches its prefixed version (`utils.anonymized_text_query`), this works for
      every way to search (dashboards, Plone search, REST API, ...).  When the query is
      restricted to some MeetingConfigs (`getConfigId` or `portal_type` index), only
      these MeetingConfigs are taken into account.
      When anonymized CSS classes change in `MeetingConfig.cssTransforms`, text indexes
      of items (items, item templates and recurring items) and meetings of the
      MeetingConfig are reindexed immediately by the `MeetingConfig.setCssTransforms`
      mutator, a warning about this was added to the field description.
      Added upgrade step to 4217.5 to reindex text indexes of items and meetings of
      MeetingConfigs anonymizing content.  Requires `imio.pm.locales` with completed
      `css_transforms_descr` translation.  See #DLIBBDC-4243.
    - Content replacing anonymized content (`MeetingConfig.cssTransforms` action `replace`)
      using the `pm-anonymized` CSS class is hidden in the black box and displayed when
      hovering it, the cursor is a `help` cursor.
    - Added fields `ConfigurablePODTemplate.template_annex_type` and
      `ConfigurablePODTemplate.template_annex_data_expr` to generate a document from
      an annex of the element instead of the POD template file: the first annex of
      this type (category or subcategory) the user may see that may be generated in
      every format of the POD template (an ODT for odt, doc, docx, rtf, an ODS for
      ods, csv, xls, xlsx, both for pdf), the POD template may not be generated when
      there is no such annex.  Such a POD template does not need an `odt_file`
      (unless reusable), the `validate_pod_file` invariant of
      `collective.documentgenerator` is overridden in `monkey.py`.
      As this annex is uploaded by users, it is rendered with a context only holding the
      texts, images and XHTML returned by `template_annex_data_expr`, expressions are evaluated
      with `RestrictedPython`, other appy functions (`pod`, `image`, ...) and builtins
      (`len`, `range`, ...) are not available.  Images (like `person.signature`) are
      inserted with the appy `document` function, for example in an ODS with
      `do cell from+ document(content=signature, wrapInPara=False)`, it may only insert
      an image of the data and may not use `at` nor `convertOptions`.
      XHTML is rendered with the appy `xhtml` function, for example `do cell from+ xhtml(decision)`,
      only texts marked as XHTML with `xhtml` in `template_annex_data_expr`
      (`python: {'decision': xhtml(item.getDecision())}`) without options, another text
      could hold an `<img>` importing a file or URL of the server.  A text is rendered,
      one paragraph by line, with the appy `text` function, for example
      `do cell from+ text(address)`, without options as appy does not escape them,
      see `documentgenerator.annex_template`.
      `template_annex_data_expr` receives the usual names (`_base_extra_expr_ctx`),
      `pod_template`, `item` or `meeting` depending on the element and `view`, the
      document generation helper view with its `print_...` methods like in POD templates,
      it is evaluated trusted as it is edited with the POD template file whose statements
      are not restricted either, an empty expression means no data, any other result must be a dict.
      Requires `collective.documentgenerator` with `DocumentGenerationView.get_document_template`,
      `DocumentGenerationView.get_evaluator` and managing POD templates without `odt_file` (3.51+).
    - Annex types `only_pdf` replaced by `accepted_formats` (`collective.iconifiedcategory`),
      a multiselect of the formats (PDF, ODT, ODS) an annex of this type may use, so for
      example an annex type used by `ConfigurablePODTemplate.template_annex_type` may only
      hold ODS files.  When duplicating an item or sending it to another `MeetingConfig`,
      an annex in a format not accepted by its annex type is not kept, the message is now
      `annex_not_kept_because_format_not_accepted_warning` and ` [${formats} required]`
      in the duplication form.  `AnnexTypeDescriptor` parameter `only_pdf` is replaced by
      `accepted_formats`.  Upgrade step to `4217.4` upgrades `collective.iconifiedcategory`.
      Requires `collective.iconifiedcategory` with `accepted_formats` (0.78+) and
      `imio.annex` checking it in quickupload.
    - When several annexes are used as template by a `ConfigurablePODTemplate` (`template_annex_type`),
      a document is generated from each of them: the download returns a zip of the generated
      documents (named like the annexes files), the mailing list attaches every document, the
      item export PDF form merges them and storing as annex replaces each annex used as
      template by its generated document (its file, title, annex type and `portal_type` are
      updated, no `scan_id` as such a template can not print it), even when it is no more
      editable (item decided, ...) as the security is managed by the POD template
      (its condition and `may_store_as_annex`), not by the annexes permissions.
      `PMDocumentGenerationView.storePodTemplateAsAnnex`, `_sendPodTemplate` and
      `_sendToRecipients` now receive the generated documents, see `_generate_documents`,
      added `PMDocumentGenerationView.get_generated_documents`.
    - Fixed `ToolInitializer.addAnnexType` that did not set `accepted_formats` and
      `only_for_meeting_managers` of the `AnnexSubTypeDescriptor` on the created subtype
      (`only_for_meeting_managers` of the annex type was set again instead).
    - When storing as annex, an annex used as template (`ConfigurablePODTemplate.template_annex_type`)
      gets every default value of the `store_as_annex` annex type (`to_sign`, `signed`, `to_approve`,
      `approved` and `publishable`, not only `to_print` and `confidential`), even when this annex type
      is in another group (an annex becoming a decision annex), what the `IconifiedCategorization.content_category`
      setter does not manage, see `PMDocumentGenerationView._store_pod_template_as_annex`.
    - The faceted filter `Annex types` (`c33`) does not display disabled annex types anymore,
      added parameter `only_enabled=False` to `EveryAnnexTypesVocabulary.__call__`, `True` for
      `ItemAnnexTypesVocabulary`.  Annex types vocabularies term title is only HTML escaped when
      `include_icon=True`, a `'` was displayed as `&#x27;`.
    - The faceted filter `Annex types` (`c33`) term titles are shorter: item annex types
      are not prefixed with the annexes group title anymore and item decision annex types
      are prefixed with `After decision`, see `ItemAnnexTypesVocabulary._annexes_group_prefix`.
    - Completed `testToolPloneMeeting.test_pm_Get_plone_groups_for_user` to check that groups
      computed while the user is anonymous are not cached as the groups of a real user
      (searches and portlets missing for a user until the cache was invalidated).
      Requires `imio.helpers` 1.3.21+.
    - Added option `Include item reference?` to `@@download-elements-annexes-batch-action`
      when downloading annexes of items (items dashboards and meeting view), the item
      reference is added to the folder name or filename prefix of the annexes in the Zip file.
- certifi 2021.10.8
- collective.contact.core 1.44.0
    - Added `use_type_term_to_search_contact` option to add a one-word translated type term
      (organization, person, role, post, list) in contacts SearchableText, to filter by type when searching.
    - Added edit icon on all contact basefields views (1.43.3).
- collective.contact.plonegroup 1.57
    - Fixed `@@display-group-users.group_title(short=True)` when organization title
      contains text between parentheses.
- collective.documentgenerator 3.51
    - Added `DocumentGenerationView.get_document_template` and `DocumentGenerationView.get_evaluator`
      used by `_render_document` to get the file to render and the appy evaluator,
      so they may be overridden to render another file than the POD template one
      or to evaluate expressions with another evaluator.
    - Do not break when updating styles or applying the mailing page style on a
      `ConfigurablePODTemplate` without `odt_file` (and not reusing another POD template),
      a package may give the file to render with `DocumentGenerationView.get_document_template`.
    - Removed the duplicated "no value" option of the `style_template` field. (MOD-1080) (3.50)
    - Converted sub-templates usage view and viewlet to z3c.table and displayed the merge variable name. (PARAF-512) (3.50)
- collective.eeafaceted.batchactions 1.17.1
    - `BaseBatchActionForm.handleCancel` redirects to the `referer` of the form
      (the page the action was triggered from) like `handleApply`, and to `HTTP_REFERER`
      if not available.  When the form is not opened in an overlay, `HTTP_REFERER` is the
      form itself, so `Cancel` displayed the form again without selected elements.
      `handleApply` and `handleCancel` only redirect to an URL of the portal
      (`portal_url.isURLInPortal`), to the context otherwise, see `BaseBatchActionForm._redirect_url`,
      a relative URL is resolved against the URL of the form before it is checked.
    - The `referer` parameter is encoded with `encodeURIComponent` in `batch_actions.js`
      instead of replacing `#` by `!` and `&` by `@`, that the form replaced back,
      so a page URL containing `@@` (or `!`) was changed to `&&` (or `#`).
- collective.eeafaceted.dashboard 0.23.3
    - Skipped the count of countable tabs hidden from the navigation, which raised a JS error.
- collective.eeafaceted.z3ctable 2.31
    - Fixed `DateColumn` displaying `EMPTY_DATE` (01/01/1950) when the brain comes from solr.
    - Require `collective.excelexport<2.0` (2.30).
    - Corrected GitHub Actions (2.30).
- collective.excelexport 1.8.4
    - Add uninstall profile.
    - Avoid ComponentLookupError by being specific about what's being included in restapi.zcml.
    - Added Transifex.net service integration to manage the translation process (1.8.3).
    - Added Spanish translation (1.8.3).
    - Updated the i18n support (1.8.3).
    - Add Python 3 compatibility (1.8.2).
    - Safely decode voc_value (fix encoding issue) + test (1.8.1).
- collective.iconifiedcategory 0.78
    - Optimized `utils.update_all_categorized_elements` (from 35% faster for
      5 elements to 55% faster for 250 elements),
      category objects and category related infos (`icon_url`, `*_activated`, ...)
      are now computed once by category instead of for every element.
      Added parameter `optimized=True`, when `False`, nothing is cached.
      The `IIconifiedInfos` adapter is now looked up for every element instead
      of changing the context of the first adapter.
      `CategorizedObjectInfoAdapter._get_basic_infos` is split, category related
      infos are computed by `_get_category_infos`.
    - Replaced category field `only_pdf` by `accepted_formats`, a multiselect of the
      formats (PDF, ODT, ODS, see `config.ACCEPTED_FORMATS`) a categorized file may use,
      every format is accepted when nothing is selected.  They are displayed with their
      extension after the category title (` [.pdf, .ods!]`) and with their title in the
      upload error message (`Adobe PDF (.pdf), LibreOffice Calc (.ods)`).  `utils.validateFileIsPDF` is
      renamed `utils.validate_file_format` (BBB alias kept), added `utils.is_accepted_format`
      and `utils.accepted_formats_label`.  Upgrade step to `2108` sets `accepted_formats`
      to `['pdf']` when `only_pdf` was `True` and removes `only_pdf`.
    - Used `self.request` instead of `self.table.request` in iconified columns `alt`
      so a column can be used without table (mainly in tests) (0.77).
- collective.zamqp 0.16.2
    - Fix issue where connection delay did not increment due to routing
      configuration error causing disconnection whiles still configuring
      exchanges, queues or bindings.
    - Fix issue where a automatic reconnection caused extra connection to be
      made, sometimes resulting in wrong delivery tags on consumed messages,
      leading to precondition failed errors when acking those messages.
- idna 2.8
- imio.actionspanel 1.72
    - In `triggerTransition`, display the exception message as an `error` portal message instead of a `warning`.
- imio.annex 2.30.0
    - PDF export (form and batch action): a single selected file is returned as is.
    - The concatenation is done by the common `utils.concatenate_pdf` function.
    - Monkeypatched `Products.CMFCore.WorkflowTool.WorkflowTool._reindexWorkflowVariables`
      to do nothing for an element without workflow (annexes, `File`, `Image`, ...),
      when an element is added, it was doing a complete reindex (every indexes and
      metadata) right before the complete index of the element so every element
      without workflow was catalogued 2 times when added.
    - While adding an annex with quickupload, check the file format with
      `collective.iconifiedcategory` `validate_file_format` (category `accepted_formats`,
      formerly `only_pdf`), a PDF file is no more always accepted.
      Requires `collective.iconifiedcategory` with `accepted_formats` (0.78+).
    - The title link of an annex in the categorized table (`columns.PrettyLinkColumn`)
      has an `id` (`utils.get_annex_anchor`, `annex-<UID>`) so an url ending
      with `#<anchor>` points to this annex.
      Requires `imio.prettylink` with the `css_id` parameter (1.25+).
    - Renamed `ConcatenateAnnexesBatchActionForm` to `ExportPDFBatchActionForm`
      for consistency with `ExportPDFForm`, the button msgid `concatenate-annexes-batch-action-but`
      is renamed to `export-pdf-batch-action-but` so the batch action view must be
      registered as `export-pdf-batch-action`.  Other `concatenate_annexes_*` msgids
      are renamed as well: `concatenate_annexes_batch_action_descr` to
      `export_pdf_batch_action_descr`, `concatenate_annexes_pdf_read_error` to
      `export_pdf_read_error` and `concatenate_annexes_pdf_too_large_error` to
      `export_pdf_too_large_error`.  Request keys `concatenate_annexes_item_pdf_error_url`
      (set when a PDF can not be read) and `concatenate_annexes_pdf_error_url`
      (returned by `render`) did not match, both are now `export_pdf_error_url`.
      Field `annex_types` is replaced by
      field `annexes` that works like `DownloadElementsAnnexesBatchActionForm.annexes`:
      it lists annexes of selected elements (not excluded by `_check_element`) using
      the vocabulary defined in `annexes_vocabulary` (`imio.annex.export_pdf_elements`
      by default, so non PDF and only previewable annexes are disabled), every
      selectable annexes are selected by default and it is sortable, annexes are
      exported in the selected order.  Max total size is checked on selected
      annexes.  Hooks `_annex_types_vocabulary` and `_element_annexes` were removed,
      use `annexes_vocabulary`, `_annexes_filters` or `_element_terms` instead.
      Logic managing field `annexes` is shared in `ElementsAnnexesMixin` (2.29.0).
    - Added `ExportZipForm`, the Zip counterpart of `ExportPDFForm` to download selected
      annexes of an element: needs to be registered as `@@export-zip-form` by the using
      applications. Zip writing moved to the `zip_annexes` and `unique_zip_path` functions,
      `ExportPDFForm` exports through the `_do_export` hook.
      Added `_default_annexes` and `_annex_from_term` hooks in `ElementsAnnexesMixin` (2.29.0).
    - `DownloadAnnexesBatchActionForm.do_zip` sets the Zip response headers once the
      Zip file is generated so the redirect done when zipping raises `LargeZipFile`
      is not served as `application/zip`.  `ExportZipForm` also manages `LargeZipFile`
      and displays an error instead of failing (2.29.0).
    - Zip logic shared by `DownloadAnnexesBatchActionForm` and `ExportZipForm` moved to
      `ZipAnnexesMixin`, so `ExportZipForm` gets the `_max_total_size`, `_zip_filename`,
      `_unique_zip_path` and `zipfiles` hooks.  `_total_size` and `do_zip` now take
      the `annexes` parameter, `do_zip` manages `LargeZipFile` and returns `None`
      in this case.  Added `_check_max_total_size(annexes)` that displays an error
      when max total size is exceeded (2.29.0).
    - Max total size check shared by `ZipAnnexesMixin` and `ExportPDFBatchActionForm`
      moved to `MaxTotalSizeMixin` (`_max_total_size`, `_total_size(annexes)` and
      `_check_max_total_size(annexes)`), the displayed error is defined by
      `too_large_error_msg` (2.29.0).
    - Fixed `export_pdf_batch_action_descr` French translation (wrong closing `<p>`
      tag, size limit is about selected annexes, greyed annexes explained) and
      removed the misleading "accept pop-ups" sentence from the Zip download
      description, the file is downloaded without opening a new window (2.29.0).
    - Fixed `export_pdf_descr` French translation (`ExportPDFForm`), use "export"
      wording, selectable elements are documents (not only annexes), explained that
      they may be reordered by drag and drop and that generating the PDF may take a
      few seconds, like for `export_pdf_batch_action_descr` (2.29.0).
    - `ExportPDFForm` (and so `ExportZipForm`) button `apply_export_pdf` (`Apply`)
      is renamed to `download_export_pdf` (`Download`, `collective.eeafaceted.batchactions`
      domain) like for `ExportPDFBatchActionForm`, so the button id is now
      `form-buttons-download_export_pdf` (2.29.0).
    - Moved `PMCheckBoxFieldWidget` from `Products.PloneMeeting` to
      `imio.annex.widgets.checkbox.OrderableCheckBoxFieldWidget` (2.28.0).
    - Renamed `AnnexesCheckBoxFieldWidget` to the more generic `OrderableCheckBoxFieldWidget`
      as it may be used for any multi-valued field, the wrapping `div` CSS class is
      `orderable_checkbox_widget` and the "None." msgid is `checkbox_widget_no_values` (2.28.0).
    - Moved `ItemExportPDFForm` from `Products.PloneMeeting` to
      `imio.annex.browser.views.ExportPDFForm`: needs to be registered as
      `@@export-pdf-form` by the using applications (2.28.0).
    - Added `ContainedAnnexesVocabulary` and `ExportPDFElementsVocabulary`
      in `imio.annex.vocabularies`, with `_prepare_annex_infos` (filter/order the listed
      annexes) and `_portal_type_title` hooks (2.28.0).
    - `ContainedAnnexesVocabulary` extra parameters (`**kwargs`) are passed to
      the `_prepare_annex_infos` hook.
      In term title, the annex part (arrow, icon, number, title, file size and what
      `_check_disable_term` adds) is rendered in a `span.contained_annex_title` and,
      when `include_parent_title`, the element title in a `span.contained_annex_parent_title`
      so it is possible to style it separately.
      Added parameter `title_kwargs` to `ContainedAnnexesVocabulary`, passed to the
      element `Title` method when `include_parent_title`, so it is possible to manage
      `Title` parameters depending on the context type (2.28.0).
    - Added `_get_annexes`, `_annex_content`, `_check_element` and `_element_annexes` hooks
      in `ConcatenateAnnexesBatchActionForm` (2.28.0).
    - Added test infrastructure (`testing.py` and `tests`) (2.28.0).
    - `OrderableCheckBoxWidget` options get an `odd`/`even` CSS class (first option
      is `odd`), recomputed after a drag and drop when the widget is `sortable` (2.28.0).
    - Set `DownloadAnnexesBatchActionForm.MAX_TOTAL_SIZE` (Zip download, also used by
      `DownloadElementsAnnexesBatchActionForm`) to 250Mb (2.28.0).
    - Added `DownloadElementsAnnexesBatchActionForm`, a variant of
      `DownloadAnnexesBatchActionForm` that works on a dashboard of elements
      containing annexes (selected elements are the annexes containers).
      Field `annexes` lists annexes of selected elements using the vocabulary defined
      in `annexes_vocabulary` (`imio.annex.contained_annexes` by default, extra
      parameters may be passed using `_element_terms`), every downloadable annexes
      are selected by default, annexes that are only previewable are disabled.
      Max total size is checked on selected annexes when applying so the user may
      unselect annexes when it is exceeded. By default every annexes are
      stored at the same level in the Zip file, field `annexes_by_folder`
      (`False` by default) stores annexes of each element in a separate folder.
      Folder name (`_zip_folder_name`, element id by default) and filename prefix
      (`_zip_filename_prefix`, no prefix by default) may be overridden, it is made
      safe (no `/`, `:`, ..., limited to `MAX_ZIP_NAME_LENGTH` characters).
      `DownloadAnnexesBatchActionForm` was refactored to ease this: annexes to
      download are computed by `_get_annexes`, path in the Zip file by `_zip_path`
      (duplicated paths are now made unique) and Zip file name by `_zip_filename` (2.28.0).
- imio.dataexchange.core 0.7.0
    - Added Python 3 support, keeping Python 2 compatibility.
    - Do not set anymore IncomingMail mail_type (0.6.1).
    - Implement basic auth for requests (0.6.0).
    - Make the dispatcher resilient to RabbitMQ restart (0.5.0).
    - Improve logging for docker containers (0.5.0).
    - Improve request messages to handle caching (0.4.0).
    - Implement `Email` dispatcher (0.4.0).
    - Add `error_count` attribute on `Request` object (0.3.1).
    - Add the path to the request message (0.3.0).
    - Handle missing client for publishers and add a reconnect feature (0.2.1).
- imio.helpers 1.3.21
    - `cache.get_plone_groups_for_user`: groups are computed for the user id of the cachekey
      (`user`, `user_id` or `REQUEST["AUTHENTICATED_USER"]`) and no more for the user of the
      security manager.  When it was anonymous or another user (`api.env.adopt_user`),
      `[]` or the groups of that other user were cached for the user id of the cachekey.
    - Added `form_target` on `BaseRenderFancyTree` to set the fancytree form `target` (DMS-1243) (1.3.20).
    - Avoided a wrong "Could not update" error in `load_type_from_package` when the xml only edits existing actions (1.3.20).
    - Added `utils.get_nbf_md5` to get the md5 of a named file content, read by chunks for a blob (PARAF-503) (1.3.20).
    - `emailer.send_email`: encode only the display names of the address headers, not the addresses
      (`reply-to: =?utf-8?q?a=40b=2Ebe?=` on Python 3) (1.3.20).
    - `emailer.send_email`: bcc recipients are no more visible in the `To` header with MailHost >= 4 (Plone 6),
      and the address headers of a previous call aren't kept on a reused message (1.3.20).
    - `cache.get_cachekey_volatile`: marked the stored cachekeys as a safe write, so plone.protect no longer
      redirects a GET to `@@confirm-action` (Plone 5.2+) (1.3.20).
    - `helpers.js` on Plone 6: the info overlays use `pat-plone-modal` and the quickupload override is skipped
      without `qq` (the rest of the file wasn't loaded) (1.3.20).
    - Replaced the import-time `pkg_resources` checks by `importlib.metadata` (`has_distribution`), `pkg_resources` is gone with setuptools 82+ (1.3.20).
    - Used pkgutil-style namespace packages, so PEP 420 packages of the same namespace are not hidden (1.3.20).
    - Added Plone 6.2 support (buildout, GitHub Actions, classifiers) (1.3.20).
    - Split documentviewer convertible types (1.3.19).
    - Added `EMPTY_DATE_IN_SOLR` constant (1.3.19).
    - Refreshed the faceted after a file download in `submitFormHelperOnsuccessDefault`
      when the response has the `X-Refresh-Faceted` header (1.3.19).
- imio.pm.locales 4.2.33.7
    - Replaced msgid `annex_not_kept_because_only_pdf_annex_type_warning` by
      `annex_not_kept_because_format_not_accepted_warning` and added msgid
      ` [${formats} required]` in `PloneMeeting` domain, annex types `only_pdf`
      is replaced by `accepted_formats`.
    - Added msgids `template_annex_type`, `template_annex_type_descr`, `template_annex_data_expr`
      and `template_annex_data_expr_descr` in `collective.documentgenerator` domain
      for the new `ConfigurablePODTemplate` fields of `Products.PloneMeeting`.
    - Removed msgids ` [only previewable]`, ` [PDF required]`, `Elements to export in PDF`,
      `export_pdf_descr` and `no_annexes` from `PloneMeeting` domain, the item export
      PDF form, its vocabulary and the checkbox widget now come from `imio.annex`
      that provides these translations in the `imio.annex` domain.
    - Added msgid `Annex types` in `eea` domain for the new items dashboard
      faceted filter.
    - Added msgid `after_decision` in `PloneMeeting` domain, used to prefix item decision
      annex types in the items dashboard `Annex types` faceted filter.
    - Completed `css_transforms_descr` French translation, replaced content is not
      found when searching and items and meetings are reindexed when replaced CSS
      classes change.
      See #DLIBBDC-4243.
    - Added msgids `category_not_available_for_proposing_group` and
      `classifier_not_available_for_proposing_group`.
    - Added msgids `wa_no_meeting`, `wa_no_meeting_conflicts` and
      `wa_added_no_meeting_error` for the `no_meeting` workflow adaptation.
    - Added msgids `Update proposing group for selected elements` and
      `update-proposing-group-batch-action-but` for the new
      `update-proposing-group-batch-action` batch action.
    - Added msgid `proposing_group_batch_action_different_proposing_groups`.
    - Added msgids `Update restricted copy groups for selected elements` and
      `update-restricted-copy-groups-batch-action-but` for the new
      `update-restricted-copy-groups-batch-action` batch action.
    - Added msgids `title_include_item_reference` and `descr_include_item_reference`
      in `PloneMeeting` domain, used by the download annexes as Zip batch action.
- imio.prettylink 1.25
    - Use `zc.buildout=3.4`.
    - Fixed content icon when the portal_type `icon_expr` is a Plone 6 icon name
      (`string:contenttype/organization`): it is resolved by the `@@iconresolver`.
      Added Plone 6.2 test config.
    - Added parameter `css_id` to `PrettyLinkAdapter`, the `id` of the rendered tag
      (the link or the `<div>` when the element is not viewable) so an url
      ending with `#<css_id>` points to it.
- imio.pyutils 1.3.0
    - Use a PEP 420 native namespace on Python 3 (setuptools 81 / Plone 6.2): the Python 3 build
      no longer ships `imio/__init__.py`. Python 2.7 keeps the `pkg_resources`-style namespace.
    - Added `utils.is_true_value` to check if a value (like an environment variable) is considered as true (1.2.3).
- plonemeeting.restapi 2.16
    - Fixed `StringFieldSerializer` when value is `None` and field has a vocabulary,
      `DisplayList.getValue` raised a `TypeError`, this was the case for an item
      created with `category=None` (when `category` is not used), it broke the
      `@item` endpoint (POST reply and GET). `None` is now returned as is, like
      `plone.restapi` `ChoiceFieldSerializer` does for DX `Choice` fields.
    - Fixed randomly failing tests: in `BaseTestCase.setUp`, call `gc.collect()`
      to release requests kept alive by reference cycles by previous tests
      (requests that ended with an exception), otherwise their skin data cleanup
      could happen in the middle of a next request, then set up skin data again (2.15).
    - Added GitHub Actions workflow to run tests, based on the
      `Products.MeetingCommunes` one (reusable `package-test-legacy` workflow).
      Use `Products.PloneMeeting` `master` branch in `buildout.cfg` (2.15).
- plonetheme.imioapps 2.70
    - Renamed `concatenate-annexes-batch-action` button icon style to
      `export-pdf-batch-action` as the batch action was renamed in `imio.annex`.
    - Highlight with a light yellow background the label (`label.horizontal`)
      of a field targeted by an anchor (`#form-widgets-x` or `#formfield-form-widgets-x`) (2.69).
    - `plonemeetingskin`: do not add the `backTo` icon to the `backTo_validated_from_waiting_advices`
      WF action button as it is actually validating the item (2.68).
    - Use same icon as `download-annexes-batch-action` for the
      `download-elements-annexes-batch-action` (download annexes of selected elements
      as a Zip file from a dashboard) (2.67).
    - Moved the `imio.annex` orderable checkbox widget (`orderable_checkbox_widget`)
      CSS from `Products.PloneMeeting` and added odd/even background colors to
      the options (2.67).
- Products.MeetingCharleroi 4.2.7
    - Re-sync `meetingitem_view.pt` following changes in `Products.PloneMeeting`
      (fields reordered at end of view, hide meeting related informations
      when using `no_meeting` workflow adaptation).
    - Fixed tests `test_pm_PreferredMeetingAndMeetingNotShownWhenNotUsingMeetings`
      (re-synced `meetingitem_view.pt`) and
      `test_pm_Validate_workflowAdaptations_removed_return_to_proposing_group_with_before_last_validation`
      (fixed in `Products.PloneMeeting`, `proposed` state is mapped to `prevalidated`
      as prevalidation is always enabled).
- Products.MeetingCommunes 4.2.17
    - Adapted follow-up templates to test if show_field follow-up.
    - Added sample icons for `Annex to sign` and `Signed annex` annexes types.
    - Added `test_pm_Show_advice_on_final_wf_transition_when_item_leaves_waiting_advices`
      that will test that a finances advice shown when it reached it's workflow final state
      is hidden again when going back from this final state but not when the item leaves
      the waiting advices state and the advice is set to `advice_given`, and that a not
      signed advice stays hidden.
    - Fixed `MCItemDocumentGenerationHelperView.print_formatted_finance_advice`
      that printed the held position of the item creator for a not given finance
      advice instead of the finance group name.
      Contact infos are now computed once by advice and `print_finance_advice`
      is called once for every used cases, it stores the matching case in
      the `finance_case` key of returned advices.
    - Fixed `MCItemDocumentGenerationHelperView.print_finance_advice(show_hidden=True)`
      that still hid advices hidden during redaction, hidden advices are now
      managed by `MeetingItem.getAdviceDataFor(hide_advices_under_redaction)`,
      they are also hidden to the advisers of the group.
- Products.MeetingCPASLalouviere 4.2.2
    - Use capitalized translations for WF transitions and states.
    - Fixed tests, new WFAdaptations `no_meeting` and
      `return_to_proposing_group_with_before_last_validation`.
- Products.MeetingLalouviere 4.2.18
    - Disable the `return_to_proposing_group_with_before_last_validation WFA`.
    - Fixed `test_pm_UpdateProposingGroupBatchActionForm`, define a not selected
      group in charge for `dg` and `intref` organizations so they are not in the
      `proposingGroupWithGroupInCharge` vocabulary.
    - Fixed `test_pm_WFA_availableWFAdaptations`, `no_meeting` WFA is now available.
- Products.MeetingLiege 4.2.18
    - Added parameter `decision_css_class="mltdecision"` to
      `MLItemDocumentGenerationHelperView.printActeContentForCollege` and
      `MLItemDocumentGenerationHelperView.printActeContentForCouncil` so the
      `mltdecision` class is added to every parapgrah of the `decision` field
      and this can be managed in the rendered document to make sure the decision
      is not split on several pages.
    - Re-sync `meetingitem_view.pt` with `Products.PloneMeeting`, hide meeting
      related informations when using `no_meeting` workflow adaptation.
- Products.MeetingMons 4.2.3
    - Fixed tests: use `tool.isManager(cfg)` in `searchitemswithfinanceadvice`
      `tal_condition`, synchronized `meetingitem_view.pt` with `PloneMeeting`
      (`no_meeting` WFA) and bypass test
      `test_pm_Validate_workflowAdaptations_removed_return_to_proposing_group_with_before_last_validation`.
- Products.MeetingNamur 4.2.4
    - Re-sync `meetingitem_view.pt` with `Products.PloneMeeting` 4.2.28.25
      (restricted copy groups, meeting deadline date, emergency motivation, item
      external infos, `no_meeting` workflow adaptation, ...), restored the
      proposing group and groups in charge displayed as structure, the item
      attendees drag and drop and the number of meeting attendees that were
      reverted in 4.2.0.  Namur specific parts and order of fields are kept.
    - Added missing fields `restrictedCopyGroups`, `meetingDeadlineDate` and
      `emergencyMotivation` to `meetingitem_edit.pt`, they were not editable in
      the edit form.  The Namur order of the fields is kept.
    - Added missing final newline to `README.rst`, the changelog title was
      rendered in the README paragraph of the package long description.
- Products.MeetingSeraing 4.2.15
    - Fixed WFA `return_to_advise` so it works with WFA `return_to_proposing_group_with_before_last_validation`
      as well as with WFA `return_to_proposing_group_with_last_validation`, transitions of state
      `returned_to_advise` are now computed depending on the returned validation state that exists.
    - Added custom field `MeetingConfig.transitionsReinitializingTakenOverBy`
      to `ITEM_WF_TRANSITION_ATTRS` so it is managed when item WF transitions changed.
    - Re-sync `meetingitem_view.pt` with `Products.PloneMeeting` (fields reordered
      at end of view, hide meeting related informations when using `no_meeting`
      workflow adaptation).
    - Added missing fields `restrictedCopyGroups`, `meetingDeadlineDate`,
      `emergencyMotivation`, `decisionEnd`, `votesObservations`,
      `meetingManagersNotesSuite`, `meetingManagersNotesEnd` and the clonable to
      other meeting configs extra fields to `meetingitem_edit.pt`, they were not
      editable in the edit form.  The Seraing order of the fields is kept.
    - Removed no more used `meeting_edit.pt`, meeting is a DX content type.
- Products.PloneHotfix20261110 1.0
    - Plone hotfix 2026-11-10: missing security declarations on the conditional modifiers
      of `portal_modifier` (`Products.CMFEditions`) and `allow_module` used on whole modules
      (`Products.CMFPlone`, `Products.MimetypesRegistry`, `plone.batching`, `plone.restapi`)
      that made unsafe functions available to restricted code.
- Products.PloneHotfix20261215 1.0
    - Plone hotfix 2026-12-15: missing permission checks in `plone_utils`
      (`deleteObjectsByPaths`, `renameObjectsByPaths`), `portal_modifier`, `portal_purgepolicy`,
      `portal_diff` and catalog queries (`allowedRolesAndUsers_range`).
- requests 2.27.1
- urllib3 1.26.20

## 4.2.36rc7 (2026-12-15)

- Products.PloneHotfix20261215 1.0
    - Plone hotfix 2026-12-15: missing permission checks in `plone_utils`
      (`deleteObjectsByPaths`, `renameObjectsByPaths`), `portal_modifier`, `portal_purgepolicy`,
      `portal_diff` and catalog queries (`allowedRolesAndUsers_range`).

## 4.2.36rc7 (2026-12-15)

- Products.PloneMeeting 4.2.29rc23
    - In the `@@store-items-template-as-annex-batch-action` (meeting view), the signers
      and eSign fields are computed for the selected POD template, they were always computed
      for the first POD template.  When another POD template is selected, the overlay is closed
      and opened again for the selected POD template, see `plonemeetingpopups.js`.
      `batchactions.compute_signers` passes the POD template to `ISignable.get_signers`.
      The form no more fails with an `AttributeError` when displayed without selected items.
- collective.eeafaceted.batchactions 1.17.1
    - `Cancel` redirects to the `referer` of the form (the page the batch action was triggered from)
      like `Apply`, and to `HTTP_REFERER` if not available.  When the form was not opened in an overlay,
      `Cancel` displayed the form again without selected elements.  `Apply` and `Cancel` only redirect
      to an URL of the portal, to the context otherwise, see `BaseBatchActionForm._redirect_url`.
    - The `referer` parameter is encoded with `encodeURIComponent` in `batch_actions.js`,
      a page URL containing `@@` (or `!`) was changed to `&&` (or `#`).
- imio.pm.locales 4.2.34rc15
    - Adapted `after_scan_change_annex_type_to_title` and `after_scan_change_annex_type_to_descr`
      (fr/en) to be generic, the annex type is changed when the signed version is received,
      from the scan document process or from an `imio.esign` session.

## 4.2.36rc7 (2026-12-14)

- Products.PloneMeeting 4.2.29rc22
    - When using `ToolPloneMeeting.advisersConfig.show_advice_on_final_wf_transition`,
      the advice is never hidden again when going from or to the `advice_given` state:
      with the default advice WF (`advice_given` is the only final state), the advice is
      only hidden when it is created, and with a custom advice WF, an advice shown when
      it reached its final WF state is not hidden again when it is set to `advice_given`
      because the item is in a state where the advice can not be given anymore.
    - Keep the `scan_id` of an annex in an esign session when its file is changed,
      it is used to get back the signed file, see `events.onAnnexFileChanged`.
      Added `esign.utils.get_annex_esign_session`.
    - Added option `Include item reference?` to `@@download-elements-annexes-batch-action`
      when downloading annexes of items (items dashboards and meeting view), the item
      reference is added to the folder name or filename prefix of the annexes in the Zip file.
      Requires `imio.pm.locales` 4.2.34rc14+.
    - Fixed `PMSignersAdapter.get_signers` that sorted the signers on the signature number
      as a string, so signature number `10` was before `2`, it is now sorted as a number.
- collective.contact.core 1.44.0
    - Added `use_type_term_to_search_contact` option to add a one-word translated type term
      (organization, person, role, post, list) in contacts SearchableText, to filter by type
      when searching.
    - Added edit icon on all contact basefields views (1.43.3).
- collective.eeafaceted.dashboard 0.23.3
    - Skipped the count of countable tabs hidden from the navigation, which raised a JS error.
- collective.eeafaceted.z3ctable 2.31
    - Fixed `DateColumn` displaying `EMPTY_DATE` (01/01/1950) when the brain comes from solr.
    - Require `collective.excelexport<2.0` (2.30).
    - Corrected GitHub Actions (2.30).
- imio.pm.locales 4.2.34rc14
    - Added msgids `title_include_item_reference` and `descr_include_item_reference`
      in `PloneMeeting` domain, used by the download annexes as Zip batch action.
- imio.pyutils 1.3.0
    - Use a PEP 420 native namespace on Python 3 (setuptools 81 / Plone 6.2): the Python 3 build
      no longer ships `imio/__init__.py`. Python 2.7 keeps the `pkg_resources`-style namespace.

## 4.2.36rc7 (2026-12-10)

- Override Plone 4.3.20 pins of `requests` (2.18.4), `urllib3` (1.22), `idna` (2.6)
  and `certifi` (2018.11.29) with the last versions supporting Python 2.7.
- Removed duplicate pins of `zc.monitor` and `zc.ngi` in `versions.cfg`,
  `zc.ngi` is now `2.1.0` (the duplicate `2.0.1` pin was the one used).
- Products.PloneMeeting 4.2.29rc21
    - Annexes used as template (`ConfigurablePODTemplate.template_annex_type`) may render
      XHTML with the appy `xhtml` function, for example `do cell from+ xhtml(decision)`,
      only texts marked as XHTML with `xhtml` in `template_annex_data_expr`
      (`python: {'decision': xhtml(item.getDecision())}`) without options, another text
      could hold an `<img>` importing a file or URL of the server.  A text is rendered,
      one paragraph by line, with the appy `text` function, for example
      `do cell from+ text(address)`, without options as appy does not escape them,
      see `documentgenerator.annex_template`.
      `template_annex_data_expr` also receives `view`, the document generation helper
      view with its `print_...` methods like in POD templates, it is evaluated trusted
      as it is edited with the POD template file whose statements are not restricted either.
    - The faceted filter `Annex types` (`c33`) term titles are shorter: item annex types
      are not prefixed with the annexes group title anymore and item decision annex types
      are prefixed with `After decision`, see `ItemAnnexTypesVocabulary._annexes_group_prefix`.
    - Content anonymized for some power observers using `MeetingConfig.cssTransforms`
      (action `replace`) is no more found by these power observers when searching.
      Words of anonymized content of items and meetings are indexed prefixed by
      `ANONYMIZED_TEXT_PREFIX` (`__anonymized_text_prefix_`) in the `SearchableText`
      and `Description` indexes: while indexing (`utils.anonymized_text_indexing`),
      `TransformTool.convertTo` is monkeypatched (`monkey.py`) to prefix these words
      when HTML is converted to `text/plain`, without using the transforms cache.
      For meetings, this is done by the `collective.dexteritytextindexer` rich text
      field converter `content.meeting.MeetingRichTextIndexFieldConverter`.
      `ZCTextIndex._apply_index` is monkeypatched (`monkey.py`): a query containing
      a term beginning with `_` returns nothing for anybody (`utils.has_underscore_term`)
      so prefixed words can never be searched, and queries of users that may see
      anonymized content (`utils.may_see_anonymized_text`) are completed so every word
      also matches its prefixed version (`utils.anonymized_text_query`), this works for
      every way to search (dashboards, Plone search, REST API, ...).  When the query is
      restricted to some MeetingConfigs (`getConfigId` or `portal_type` index), only
      these MeetingConfigs are taken into account.
      When anonymized CSS classes change in `MeetingConfig.cssTransforms`, text indexes
      of items (items, item templates and recurring items) and meetings of the
      MeetingConfig are reindexed immediately by the `MeetingConfig.setCssTransforms`
      mutator, a warning about this was added to the field description.
      Added upgrade step to 4217.5 to reindex text indexes of items and meetings of
      MeetingConfigs anonymizing content.  Requires `imio.pm.locales` with completed
      `css_transforms_descr` translation.  See #DLIBBDC-4243.
    - Content replacing anonymized content (`MeetingConfig.cssTransforms` action `replace`)
      using the `pm-anonymized` CSS class is hidden in the black box and displayed when
      hovering it, the cursor is a `help` cursor.
    - Completed `testToolPloneMeeting.test_pm_Get_plone_groups_for_user` to check that groups
      computed while the user is anonymous are not cached as the groups of a real user
      (searches and portlets missing for a user until the cache was invalidated).
      Requires `imio.helpers` 1.3.21+.
    - Registered the `imio.esign` `esign-acroform-errors` viewlet on items and meetings
      to display the signature and seal tags errors of their annexes in a draft esign session
      (`esign.viewlets.PMAcroformErrorsViewlet`, only displayed to users able to see the
      `esign-item-session-info` viewlet).
      When a session can not be sent because of these errors, files are located by the
      reference and meeting date of their item or by the date of their meeting
      (`PMExternalSessionCreateView.get_container_title`).
    - In the `esign-acroform-errors` viewlet, a file in error links to the annexes tab
      (`@@categorized-annexes`) of its item or meeting instead of the annex view,
      with an anchor (`imio.annex` `utils.get_annex_anchor`) that highlights the annex,
      see `PMAcroformErrorsViewlet.file_url`.
    - Removed the `used_pod_template_id` field from the `annex` and `annexDecision` types
      (upgrade step to 4218.1),
      an annex generated from a POD template (stored as annex) stores the POD template UID
      in the `conv_from_uid` attribute (like `collective.documentgenerator` `convert_and_save_file` does)
      so `imio.esign` does not check the acroform tags of generated annexes.
      Use `utils.is_generated_annex` that still manages `used_pod_template_id` of existing annexes,
      only when `conv_from_uid` is not set as an annex used as template keeps it.
- certifi 2021.10.8
- collective.zamqp 0.16.2
    - Fix issue where connection delay did not increment due to routing
      configuration error causing disconnection whiles still configuring
      exchanges, queues or bindings.
    - Fix issue where a automatic reconnection caused extra connection to be
      made, sometimes resulting in wrong delivery tags on consumed messages,
      leading to precondition failed errors when acking those messages.
- idna 2.8
- imio.dataexchange.core 0.7.0
    - Added Python 3 support, keeping Python 2 compatibility.
    - Do not set anymore IncomingMail mail_type (0.6.1).
    - Implement basic auth for requests (0.6.0).
    - Make the dispatcher resilient to RabbitMQ restart (0.5.0).
    - Improve logging for docker containers (0.5.0).
    - Improve request messages to handle caching (0.4.0).
    - Implement `Email` dispatcher (0.4.0).
    - Add `error_count` attribute on `Request` object (0.3.1).
    - Add the path to the request message (0.3.0).
    - Handle missing client for publishers and add a reconnect feature (0.2.1).
- imio.esign 1.1.2
    - In `utils.add_files_to_session`, reuse the session used for the previous file
      if it is still a draft that may receive the file instead of calling
      `utils.discriminate_sessions` (that walks every sessions) for every file,
      sessions are discriminated again when the session is full.
      Added `utils.session_may_receive` to check the session limits without
      changing the session, the session is marked `draft_full`
      by `utils.add_files_to_session` once a file makes it reach the limits and by
      `utils.discriminate_sessions` when it can not receive the files.
    - Added parameter `annex` to `utils.get_filesize` so the annex is not looked up
      again when it is already available, used by `utils.add_files_to_session` that
      was getting every annex twice from the catalog.
    - In `utils.add_files_to_session`, a file that is not found is skipped (and logged)
      instead of failing with an `AttributeError` (and possibly creating an empty session).
- imio.helpers 1.3.21
    - `cache.get_plone_groups_for_user`: groups are computed for the user id of the cachekey
      (`user`, `user_id` or `REQUEST["AUTHENTICATED_USER"]`) and no more for the user of the
      security manager.  When it was anonymous or another user (`api.env.adopt_user`),
      `[]` or the groups of that other user were cached for the user id of the cachekey.
- imio.pm.locales 4.2.34rc13
    - Replaced msgid `annex_not_kept_because_only_pdf_annex_type_warning` by
      `annex_not_kept_because_format_not_accepted_warning` and added msgid
      ` [${formats} required]` in `PloneMeeting` domain, annex types `only_pdf`
      is replaced by `accepted_formats`.
    - Added msgids `template_annex_type`, `template_annex_type_descr`, `template_annex_data_expr`
      and `template_annex_data_expr_descr` in `collective.documentgenerator` domain
      for the new `ConfigurablePODTemplate` fields of `Products.PloneMeeting`.
    - Added msgid `after_decision` in `PloneMeeting` domain, used to prefix item decision
      annex types in the items dashboard `Annex types` faceted filter.
    - Completed `css_transforms_descr` French translation, replaced content is not
      found when searching and items and meetings are reindexed when replaced CSS
      classes change.
      See #DLIBBDC-4243.
- requests 2.27.1
- urllib3 1.26.20

## 4.2.36rc7 (2026-12-08)

- Use branch `1.x` for `collective.dms.scanbehavior` and `collective.js.tooltipster` in `sources.cfg`.
- Do not use sources for `collective.behavior.internalnumber` in `dev.cfg`.
- Run the `imio.esign` tests with the `test` part in `dev.cfg`.
- Products.PloneMeeting 4.2.29rc20
    - A MeetingManager may not delete an esign session live in Paraphéo
      (`sent`, `to_sign`, `signed` or `returned`) nor remove an annex or an item
      from it anymore, only a `Manager` may, see `imio.esign.utils.may_remove_session_files`.
      An annex in such a session may not be deleted, except by a `Manager`
      (it was only checked for state `to_sign` and also for a `Manager`),
      removed `adapters.ESIGN_SESSION_STATES_PREVENTING_ANNEX_DELETION` (#PM-4362).
    - An annex in an esign session live in Paraphéo may not be edited anymore,
      except by a `Manager`, like it may not be deleted: the edit action is not displayed
      (`AnnexActionsPanelView.mayEdit`) and the edit form raises `Unauthorized`
      (new `browser.annexes.AnnexEdit`), see new helper `esign.utils.may_change_annex_in_esign_session`
      also used by `AnnexContentDeletableAdapter.mayDelete` (#PM-4362).
    - Unconfigure the `plone.app.linkintegrity` subscribers updating references to
      linked elements each time an `Archetypes` element is created, copied or modified
      (see `linkintegrity.zcml`), as link integrity is disabled globally. It parsed
      every rich text field of an item each time an annex was added to it.
    - Disable link integrity checks globally (checks done when removing elements)
      when installing and in the upgrade step to `4218.1`.
    - Added upgrade step to `4218.1` that runs upgrade steps `4217` to `4217.4`
      and `Migrate_To_4218._configureExtraAllowedContentForCKeditor` for sites
      migrated with the first version of the upgrade step to `4218` (`4217` to `4218`)
      that did not run these steps added after.
      Fixed upgrade step to `4217` that was calling `migrate_to_4216.migrate`.
    - Speed up the check that an annex is not already in an esign session not
      in state `finalized` (when adding annexes to a session and in vocabulary
      `contained_annexes_to_sign_vocabulary`) by getting the session of the annex
      from the `imio.esign` `uids` mapping instead of walking (and copying) every
      sessions, see new helper `esign.utils.get_not_finalized_session_id`.
    - In `PMDocumentGenerationView.storePodTemplateAsAnnex`, add the stored generated
      document and the selected annexes to the esign session at once, so session
      infos are computed once and selected annexes use the same session infos as the
      generated document, including the seal when `esign_include_seal` is enabled
      on the POD template (selected annexes were added without the seal so they were
      added to another session).  The session title and discriminators expressions
      receive the first annex, the stored generated document when there is one.
    - Cache `PMSignersAdapter.get_watchers` in the `REQUEST` as it is called
      for every element added to an esign session, by a batch action for example.
    - When adding annexes to an esign session, only reindex the `scan_id` of an
      annex when a new `scan_id` is set, an existing `scan_id` is already indexed.
    - In `PMDocumentGenerationView.storePodTemplateAsAnnex` and
      `batchactions.compute_signers`, get the annex type unrestrictedly using
      `uuidToObject(unrestricted=True)` so it does not depend on the user being
      able to view the annex type in the configuration.
    - Fixed `esign.utils.get_item_esign_signatories` that passed extra parameters
      as positional arguments to `MeetingItem.getCertifiedSignatures`, so passing
      `from_group_in_charge=True` was using the `MeetingConfig` certified signatures.
    - Speed up the `esignsession` etag computed on every item/meeting view, get the
      sessions of the element files from the `imio.esign` `c_uids` and `uids` mappings
      instead of walking (and copying) every sessions.
    - Speed up getting item attendees and signatories, used for example to get
      esign signers: added parameter `item_uid` to `Meeting.get_item_signatories`
      to only get signatories of one item instead of computing it for every items,
      `MeetingItem.get_attendees` and `MeetingItem._order_contacts` use a `set`
      to check presence and `MeetingItem.get_attendees` does not order item absents,
      excused and non attendees as it only checks if an attendee is not present.
    - Added parameter `item_uid` to `Meeting.get_item_absents`, `Meeting.get_item_excused`
      and `Meeting.get_item_non_attendees` to only get not present of one item instead of
      copying it for every items, used by `MeetingItem.get_item_absents`,
      `MeetingItem.get_item_excused` and `MeetingItem.get_item_non_attendees`.
    - In `esign.utils._add_annexes_to_sign_session`, take into account parameter
      `show_msg`, the "added to sessions" confirmation is shown once and only when
      `show_msg=True` (so not by the store POD template as annex batch action),
      warnings are always shown.
    - Security: check that the POD template can be generated on the context:
      - in `PMDocumentGenerationView.generate_and_download_doc` when storing as annex,
        the document generation checks it but the document is not generated when storing
        an empty file or when not storing the generated document, so a user able to view
        an element could add annexes to an esign session using the store as annex form;
      - in the `@@available-mailing-lists` view that displays the mailing lists recipients
        e-mail addresses, the given `template_uid` must also be a POD template;
      - when displaying the `@@store-pod-temlate-as-annex-form`.
    - Managing an esign session (send to external service, delete, recreate) is only
      possible for the MeetingManagers of the `MeetingConfig` the session was created for,
      the `imio.esign: Manage Sessions` permission was checked on `portal_plonemeeting`
      where every MeetingManagers are `MeetingManager`, see new helper
      `esign.utils.may_manage_session`.
    - When adding annexes to an esign session, reindex the new annex `scan_id` without
      updating every metadata as `scan_id` is only an index.
    - Added performance test storing a POD template as annex for 50 items and adding
      it with an annex of each item to esign sessions, `_setup_esign` test helper was
      moved to `tests/helpers.py` so it can be used by `testViews` and `testPerformances`.
    - Added fields `ConfigurablePODTemplate.template_annex_type` and
      `ConfigurablePODTemplate.template_annex_data_expr` to generate a document from
      an annex of the element instead of the POD template file: the first annex of
      this type (category or subcategory) the user may see that may be generated in
      every format of the POD template (an ODT for odt, doc, docx, rtf, an ODS for
      ods, csv, xls, xlsx, both for pdf), the POD template may not be generated when
      there is no such annex.  Such a POD template does not need an `odt_file`
      (unless reusable), the `validate_pod_file` invariant of
      `collective.documentgenerator` is overridden in `monkey.py`.
      As this annex is uploaded by users, it is rendered with a context only holding the
      texts and images returned by `template_annex_data_expr`, expressions are evaluated
      with `RestrictedPython`, other appy functions (`xhtml`, `pod`, ...) and builtins
      (`len`, `range`, ...) are not available.  Images (like `person.signature`) are
      inserted with the appy `document` function, for example in an ODS with
      `do cell from+ document(content=signature, wrapInPara=False)`, it may only insert
      an image of the data and may not use `at` nor `convertOptions`,
      see `documentgenerator.annex_template`.
      `template_annex_data_expr` receives the usual names (`_base_extra_expr_ctx`),
      `pod_template` and `item` or `meeting` depending on the element, an empty
      expression means no data, any other result must be a dict.
      Requires `collective.documentgenerator` with `DocumentGenerationView.get_document_template`,
      `DocumentGenerationView.get_evaluator` and managing POD templates without `odt_file` (3.51+).
    - Annex types `only_pdf` replaced by `accepted_formats` (`collective.iconifiedcategory`),
      a multiselect of the formats (PDF, ODT, ODS) an annex of this type may use, so for
      example an annex type used by `ConfigurablePODTemplate.template_annex_type` may only
      hold ODS files.  When duplicating an item or sending it to another `MeetingConfig`,
      an annex in a format not accepted by its annex type is not kept, the message is now
      `annex_not_kept_because_format_not_accepted_warning` and ` [${formats} required]`
      in the duplication form.  `AnnexTypeDescriptor` parameter `only_pdf` is replaced by
      `accepted_formats`.  Upgrade step to `4217.4` upgrades `collective.iconifiedcategory`.
      Requires `collective.iconifiedcategory` with `accepted_formats` (0.78+) and
      `imio.annex` checking it in quickupload.
    - When several annexes are used as template by a `ConfigurablePODTemplate` (`template_annex_type`),
      a document is generated from each of them: the download returns a zip of the generated
      documents (named like the annexes files), the mailing list attaches every document, the
      item export PDF form merges them and storing as annex replaces each annex used as
      template by its generated document (its file, title, annex type and `portal_type` are
      updated, no `scan_id` as such a template can not print it), even when it is no more
      editable (item decided, ...) as the security is managed by the POD template
      (its condition and `may_store_as_annex`), not by the annexes permissions.
      `PMDocumentGenerationView.storePodTemplateAsAnnex`, `_sendPodTemplate` and
      `_sendToRecipients` now receive the generated documents, see `_generate_documents`,
      added `PMDocumentGenerationView.get_generated_documents`.
    - Fixed `ToolInitializer.addAnnexType` that did not set `accepted_formats` and
      `only_for_meeting_managers` of the `AnnexSubTypeDescriptor` on the created subtype
      (`only_for_meeting_managers` of the annex type was set again instead).
    - When storing as annex, an annex used as template (`ConfigurablePODTemplate.template_annex_type`)
      gets every default value of the `store_as_annex` annex type (`to_sign`, `signed`, `to_approve`,
      `approved` and `publishable`, not only `to_print` and `confidential`), even when this annex type
      is in another group (an annex becoming a decision annex), what the `IconifiedCategorization.content_category`
      setter does not manage, see `PMDocumentGenerationView._store_pod_template_as_annex`.
    - The faceted filter `Annex types` (`c33`) does not display disabled annex types anymore,
      added parameter `only_enabled=False` to `EveryAnnexTypesVocabulary.__call__`, `True` for
      `ItemAnnexTypesVocabulary`.  Annex types vocabularies term title is only HTML escaped when
      `include_icon=True`, a `'` was displayed as `&#x27;`.
    - In the store as annex batch action, the item title displayed above its annexes
      to add to the esign session includes the item reference,
      see `EveryContainedAnnexesToSignVocabulary`.  In forms (batch actions, ...),
      the annex displayed under its item title is in bold.
    - The esign recreate session form displays the item reference in the item
      pretty link, see `PMRecreateSessionFormView.get_file_link`.
    - In the `@@parapheo` Files column, the `remove_item_from_esign_session` action
      of the annex actions panel is displayed next to the annex details, after an
      `Actions:` label and the `More infos` link, see `PMSessionFilesView._get_remove_from_session_link`.
      This action asks for a confirmation (`are_you_sure`), in the `@@parapheo`
      Files column and in the annex actions panel, see `plonemeeting.js`.
- collective.contact.plonegroup 1.57
    - Fixed `@@display-group-users.group_title(short=True)` when organization title
      contains text between parentheses.
- collective.documentgenerator 3.51
    - Added `DocumentGenerationView.get_document_template` and `DocumentGenerationView.get_evaluator`
      used by `_render_document` to get the file to render and the appy evaluator,
      so they may be overridden to render another file than the POD template one
      or to evaluate expressions with another evaluator.
    - Do not break when updating styles or applying the mailing page style on a
      `ConfigurablePODTemplate` without `odt_file` (and not reusing another POD template),
      a package may give the file to render with `DocumentGenerationView.get_document_template`.
    - Removed the duplicated "no value" option of the `style_template` field. (MOD-1080)
    - Converted sub-templates usage view and viewlet to z3c.table and displayed the merge variable name. (PARAF-512)
- collective.iconifiedcategory 0.78
    - Optimized `utils.update_all_categorized_elements` (from 35% faster for
      5 elements to 55% faster for 250 elements),
      category objects and category related infos (`icon_url`, `*_activated`, ...)
      are now computed once by category instead of for every element.
      Added parameter `optimized=True`, when `False`, nothing is cached.
      The `IIconifiedInfos` adapter is now looked up for every element instead
      of changing the context of the first adapter.
      `CategorizedObjectInfoAdapter._get_basic_infos` is split, category related
      infos are computed by `_get_category_infos`.
    - Replaced category field `only_pdf` by `accepted_formats`, a multiselect of the
      formats (PDF, ODT, ODS, see `config.ACCEPTED_FORMATS`) a categorized file may use,
      every format is accepted when nothing is selected.  They are displayed with their
      extension after the category title (` [.pdf, .ods!]`) and with their title in the
      upload error message (`Adobe PDF (.pdf), LibreOffice Calc (.ods)`).  `utils.validateFileIsPDF` is
      renamed `utils.validate_file_format` (BBB alias kept), added `utils.is_accepted_format`
      and `utils.accepted_formats_label`.  Upgrade step to `2108` sets `accepted_formats`
      to `['pdf']` when `only_pdf` was `True` and removes `only_pdf`.
    - Used `self.request` instead of `self.table.request` in iconified columns `alt`
      so a column can be used without table (mainly in tests).
- imio.annex 2.30.0
    - PDF export (form and batch action): a single selected file is returned as is.
    - The concatenation is done by the common `utils.concatenate_pdf` function.
    - Monkeypatched `Products.CMFCore.WorkflowTool.WorkflowTool._reindexWorkflowVariables`
      to do nothing for an element without workflow (annexes, `File`, `Image`, ...),
      when an element is added, it was doing a complete reindex (every indexes and
      metadata) right before the complete index of the element so every element
      without workflow was catalogued 2 times when added.
    - While adding an annex with quickupload, check the file format with
      `collective.iconifiedcategory` `validate_file_format` (category `accepted_formats`,
      formerly `only_pdf`), a PDF file is no more always accepted.
      Requires `collective.iconifiedcategory` with `accepted_formats` (0.78+).
    - The title link of an annex in the categorized table (`columns.PrettyLinkColumn`)
      has an `id` (`utils.get_annex_anchor`, `annex-<UID>`) so an url ending
      with `#<anchor>` points to this annex.
      Requires `imio.prettylink` with the `css_id` parameter (1.25+).
- imio.esign 1.1.1
    - A session that is live in Paraphéo (`utils.LIVE_SESSION_STATES`: `sent`, `to_sign`,
      `signed`, `returned`) may only be deleted or have files removed from it by a `Manager`,
      see `utils.may_remove_session_files`. This is only done in the application, the files
      could then be added to another session, be signed twice in Paraphéo and be overwritten
      by the wrong version when returned. The delete button of the sessions listing and the
      `remove-from-esign-session` and `remove-item-from-esign-session` actions are not available,
      calling the views raises `Unauthorized` (PARAF-587).
    - `pdftotext` is killed after 15 seconds (`acroform.PDFTOTEXT_TIMEOUT`):
      a malformed pdf could make it hang and block the thread.
      When the text of a file cannot be extracted (pdftotext not runnable, timeout, corrupt file...), the error is logged
      with its traceback and an error portal message asks the user to report it to the service provider.
    - Fixed `events.on_categorized_annex_updated` that updated the size of every session
      of the annex container when the size of an annex changed, only the size of the session
      holding the annex is updated now.
    - Added acroform signature and seal tags validation (PARAF-503).
    - Acroform tags (PARAF-503):
      the tags found in a file are stored with its md5 in the `imio.esign` annotation of the file
      (`acroform_tags`), updated when the annex is modified (file only read again if its md5 changed),
      errors are computed from these tags against the signers and seal.
      The `esign-acroform-errors` viewlet uses the stored tags, is only displayed to users able
      to see the session info viewlet (`AcroformErrorsViewlet.session_info_viewlet_class`),
      uses the portal message markup of the running Plone version and lists
      `error: link to the file`, telling that the session can not be created in Parapheo.
      When a session can not be sent, one error message is displayed by file, the file being
      located by its position in the session, its container title
      (`ExternalSessionCreateView.get_container_title`, may be overridden) and its title.
      `@@external-esign-session-create` refuses a session that is not a draft anymore (`views.DRAFT_STATES`),
      it is neither checked nor sent again. The send icon of the sessions table is disabled once clicked,
      so a double click does not send the session twice.
      The tags found are only displayed for annexes to sign (when created, set to sign or modified),
      the file of other annexes is not read anymore. For annexes to sign that are not in a session yet,
      this may be disabled with the new `check_annexes_tags_outside_session` setting (enabled by default,
      upgrade step to 1004) when a lot of annexes to sign are added at once, annexes in a session
      are always checked. Files generated from a template are not checked, they are recognized
      by the `conv_from_uid` attribute (set before the creation events, like
      `collective.documentgenerator` `convert_and_save_file` does), the `documentgenerator`
      annotation or the published document-generation view.
      `@@session-annotation-info` only renders `uid`/`context_uid` as links.
    - Stored the acroform tags on the file instead of the session, displayed by `@@session-annotation-info` (PARAF-503).
    - `AcroformErrorsViewlet.errors` gets the sessions of a container from the `c_uids` and `uids`
      annotation indexes instead of `get_sessions_for`, that scans and copies all the sessions at each view.
    - Added `check_generated_annexes_tags` setting (disabled by default, upgrade step to 1004):
      when enabled, the acroform tags of an annex generated from a template are also displayed
      when it is added, set to sign or modified.
    - Added `AcroformErrorsViewlet.file_url`, the url of the link to a file in error, to be overridden
      (by default the file view, None to display only the file title).
    - Acroform tags all or nothing, a tag unclosed or wrapped over lines is malformed (PARAF-503).
- imio.helpers 1.3.20
    - Added `form_target` on `BaseRenderFancyTree` to set the fancytree form `target` (DMS-1243).
    - Avoided a wrong "Could not update" error in `load_type_from_package` when the xml only edits existing actions.
    - Added `utils.get_nbf_md5` to get the md5 of a named file content, read by chunks for a blob (PARAF-503).
    - `emailer.send_email`: encode only the display names of the address headers, not the addresses
      (`reply-to: =?utf-8?q?a=40b=2Ebe?=` on Python 3).
    - `emailer.send_email`: bcc recipients are no more visible in the `To` header with MailHost >= 4 (Plone 6),
      and the address headers of a previous call aren't kept on a reused message.
    - `cache.get_cachekey_volatile`: marked the stored cachekeys as a safe write, so plone.protect no longer
      redirects a GET to `@@confirm-action` (Plone 5.2+).
    - `helpers.js` on Plone 6: the info overlays use `pat-plone-modal` and the quickupload override is skipped
      without `qq` (the rest of the file wasn't loaded).
    - Replaced the import-time `pkg_resources` checks by `importlib.metadata` (`has_distribution`), `pkg_resources` is gone with setuptools 82+.
    - Used pkgutil-style namespace packages, so PEP 420 packages of the same namespace are not hidden.
    - Added Plone 6.2 support (buildout, GitHub Actions, classifiers).
- imio.prettylink 1.25
    - Use `zc.buildout=3.4`.
    - Fixed content icon when the portal_type `icon_expr` is a Plone 6 icon name
      (`string:contenttype/organization`): it is resolved by the `@@iconresolver`.
      Added Plone 6.2 test config.
    - Added parameter `css_id` to `PrettyLinkAdapter`, the `id` of the rendered tag
      (the link or the `<div>` when the element is not viewable) so an url
      ending with `#<css_id>` points to it.
- imio.zamqp.core 0.13.2
    - Added `DMSMainFile._is_esign_file_awaited` to know if a file signed in Paraphéo
      is awaited by its esign session: the file is in a session that may return its files
      (`consumer.ESIGN_RETURNING_STATES`) and was not received yet. A file signed in a session
      deleted in the application but not in Paraphéo would otherwise overwrite the file.
      The returned file does not tell the session it was signed in, so it is still accepted
      when the file was added since to another session sent to Paraphéo: this relies on
      `imio.esign`, where only a `Manager` may delete a session live in Paraphéo or remove
      files from it (PARAF-587).
- imio.zamqp.pm 0.23
    - In `IconifiedAnnex.update`, do not update an annex with a file signed in Paraphéo
      when its esign session does not await it, see `DMSMainFile._is_esign_file_awaited`,
      an error is logged. Requires `imio.zamqp.core>=0.13.2` (PARAF-587).
    - Added GitHub Actions tests and fixed tests: the test layer loads the
      `Products.PloneMeeting` testing ZCML instead of `includeDependencies`
      (ZCML conflict), barcode tests enable `MeetingConfig.annexEditorMayInsertBarcode`
      and a barcode can not be inserted twice, the store items template as annex
      batch action needs the `store_generated_document` field.
- plonemeeting.restapi 2.16
    - Fixed `StringFieldSerializer` when value is `None` and field has a vocabulary,
      `DisplayList.getValue` raised a `TypeError`, this was the case for an item
      created with `category=None` (when `category` is not used), it broke the
      `@item` endpoint (POST reply and GET). `None` is now returned as is, like
      `plone.restapi` `ChoiceFieldSerializer` does for DX `Choice` fields.

## 4.2.36rc7 (2026-11-26)

- Use branch `1.x` for `collective.behavior.talcondition` in `sources.cfg`.
- Products.PloneMeeting 4.2.29rc19
    - Items updated by batch action `UpdateProposingGroupBatchActionForm`
      are not considered modified (modification date is kept),
      added parameter `notify_modified=True` to `MeetingItem._update_after_edit`.
    - Renamed `PMConcatenateAnnexesBatchActionForm` to `PMExportPDFBatchActionForm`
      and batch action `concatenate-annexes-batch-action` to `export-pdf-batch-action`,
      based on `imio.annex` `ExportPDFBatchActionForm`.
      Annex types to export are no more selected, annexes to export are selected
      (and ordered) in a list of the annexes of selected items (annexes and decision
      annexes), coherent with the faceted `Annexes` and `Annex types` filters like it
      is the case for `PMDownloadElementsAnnexesBatchActionForm`, see vocabulary
      `Products.PloneMeeting.vocabularies.export_pdf_annexes_vocabulary`, non PDF
      annexes are disabled.  Logic shared with `PMDownloadElementsAnnexesBatchActionForm`
      is in `PMElementsAnnexesMixin`.
      Requires `imio.annex` with `ExportPDFBatchActionForm` (2.29.0+).
    - Adapted JS `itemExportPDF` as the `imio.annex` `ExportPDFForm` button
      `apply_export_pdf` (`Apply`) is renamed to `download_export_pdf` (`Download`),
      the item export PDF popup is closed when clicking on it.
      Requires `imio.annex` with `download_export_pdf` button (2.29.0+).
    - `PMSignersAdapter.get_discriminators` returns a tuple of strings as expected
      by `imio.esign` instead of the discriminators joined in a single string that was
      compared as a set of characters, so different discriminators made of the same
      characters (like UIDs) were using the same esign session.
      A `ValueError` is raised when `MeetingConfig.eSignDiscriminatorsTALExpr`
      does not return a tuple or a list of strings so the configuration is fixed,
      a returned list is turned into a tuple, default value is now `python: (cfg.getId(), )`.
    - Display item labels between item title and item reference in the `Files` column
      of `@@parapheo` (`@@esign-session-files`) like in the dashboards, labels and
      item reference are now rendered by the `@@static-infos` view.
      Fixed `@@static-infos` rendering an empty labels block for items that never had labels.
- imio.annex 2.29.0
    - Renamed `ConcatenateAnnexesBatchActionForm` to `ExportPDFBatchActionForm`
      for consistency with `ExportPDFForm`, the button msgid `concatenate-annexes-batch-action-but`
      is renamed to `export-pdf-batch-action-but` so the batch action view must be
      registered as `export-pdf-batch-action`.  Other `concatenate_annexes_*` msgids
      are renamed as well: `concatenate_annexes_batch_action_descr` to
      `export_pdf_batch_action_descr`, `concatenate_annexes_pdf_read_error` to
      `export_pdf_read_error` and `concatenate_annexes_pdf_too_large_error` to
      `export_pdf_too_large_error`.  Request keys `concatenate_annexes_item_pdf_error_url`
      (set when a PDF can not be read) and `concatenate_annexes_pdf_error_url`
      (returned by `render`) did not match, both are now `export_pdf_error_url`.
      Field `annex_types` is replaced by
      field `annexes` that works like `DownloadElementsAnnexesBatchActionForm.annexes`:
      it lists annexes of selected elements (not excluded by `_check_element`) using
      the vocabulary defined in `annexes_vocabulary` (`imio.annex.export_pdf_elements`
      by default, so non PDF and only previewable annexes are disabled), every
      selectable annexes are selected by default and it is sortable, annexes are
      exported in the selected order.  Max total size is checked on selected
      annexes.  Hooks `_annex_types_vocabulary` and `_element_annexes` were removed,
      use `annexes_vocabulary`, `_annexes_filters` or `_element_terms` instead.
      Logic managing field `annexes` is shared in `ElementsAnnexesMixin`.
    - Added `ExportZipForm`, the Zip counterpart of `ExportPDFForm` to download selected
      annexes of an element: needs to be registered as `@@export-zip-form` by the using
      applications. Zip writing moved to the `zip_annexes` and `unique_zip_path` functions,
      `ExportPDFForm` exports through the `_do_export` hook.
      Added `_default_annexes` and `_annex_from_term` hooks in `ElementsAnnexesMixin`.
    - `DownloadAnnexesBatchActionForm.do_zip` sets the Zip response headers once the
      Zip file is generated so the redirect done when zipping raises `LargeZipFile`
      is not served as `application/zip`.  `ExportZipForm` also manages `LargeZipFile`
      and displays an error instead of failing.
    - Zip logic shared by `DownloadAnnexesBatchActionForm` and `ExportZipForm` moved to
      `ZipAnnexesMixin`, so `ExportZipForm` gets the `_max_total_size`, `_zip_filename`,
      `_unique_zip_path` and `zipfiles` hooks.  `_total_size` and `do_zip` now take
      the `annexes` parameter, `do_zip` manages `LargeZipFile` and returns `None`
      in this case.  Added `_check_max_total_size(annexes)` that displays an error
      when max total size is exceeded.
    - Max total size check shared by `ZipAnnexesMixin` and `ExportPDFBatchActionForm`
      moved to `MaxTotalSizeMixin` (`_max_total_size`, `_total_size(annexes)` and
      `_check_max_total_size(annexes)`), the displayed error is defined by
      `too_large_error_msg`.
    - Fixed `export_pdf_batch_action_descr` French translation (wrong closing `<p>`
      tag, size limit is about selected annexes, greyed annexes explained) and
      removed the misleading "accept pop-ups" sentence from the Zip download
      description, the file is downloaded without opening a new window.
    - Fixed `export_pdf_descr` French translation (`ExportPDFForm`), use "export"
      wording, selectable elements are documents (not only annexes), explained that
      they may be reordered by drag and drop and that generating the PDF may take a
      few seconds, like for `export_pdf_batch_action_descr`.
    - `ExportPDFForm` (and so `ExportZipForm`) button `apply_export_pdf` (`Apply`)
      is renamed to `download_export_pdf` (`Download`, `collective.eeafaceted.batchactions`
      domain) like for `ExportPDFBatchActionForm`, so the button id is now
      `form-buttons-download_export_pdf`.
- imio.esign 1.0.6
    - Discriminators must be a tuple of strings, this is checked by `utils.check_discriminators`
      in `add_files_to_session`, `create_session` and `discriminate_sessions` that raise a
      `TypeError` otherwise. Discriminators are compared as sets so a string was compared as
      a set of characters and different strings made of the same characters (like UIDs) were
      added to the same session. `ISignable.get_discriminators` must return a tuple.
      Added `utils.get_session_discriminators` to get discriminators stored on a session
      as a tuple, sessions created before may store a list or a string.
- imio.pm.locales 4.2.34rc12
    - Added msgid `The "${field_title}" of meeting configuration "${cfg_title}" must return
      a tuple or a list of strings, returned value is "${value}"!` raised when
      `MeetingConfig.eSignDiscriminatorsTALExpr` returns a wrong value.
      Adapted `esign_discriminators_tal_expr_descr` (fr), the expression may return
      a tuple or a list, example is now `python: (cfg.getId(), )`.
- plonetheme.imioapps 2.70
    - Renamed `concatenate-annexes-batch-action` button icon style to
      `export-pdf-batch-action` as the batch action was renamed in `imio.annex`.
- plonemeeting.restapi 2.15
    - Fixed randomly failing tests: in `BaseTestCase.setUp`, call `gc.collect()`
      to release requests kept alive by reference cycles by previous tests
      (requests that ended with an exception), otherwise their skin data cleanup
      could happen in the middle of a next request, then set up skin data again.
    - Added GitHub Actions workflow to run tests, based on the
      `Products.MeetingCommunes` one (reusable `package-test-legacy` workflow).
      Use `Products.PloneMeeting` `master` branch in `buildout.cfg`.
