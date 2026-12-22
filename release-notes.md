Automated Release PR
---


## [0.5.0](https://github.com/TeamWarp/warp-cli/compare/v0.4.0...v0.5.0) (2026-12-22)


###   BREAKING CHANGES

* **api:** flags `pay-rates list --type`  value kinds differ (unknown vs string) (review: direction-dependent; read the hunk)
* **api:** 86 breaking changes to the SDK surface.
    - flags `bank-accounts list --worker-id`  flag name differs for param `workerIds` (breaking: renamed; the old spelling no longer resolves)
    - flags `bank-accounts list --worker-id`  declared value kinds differ (array of string vs array) (breaking: changed in a way existing callers can observe)
    - flags `bank-accounts list --status`  flag name differs for param `statuses` (breaking: renamed; the old spelling no longer resolves)
    - &and 83 more breaking changes (see the commit body)
* **api:** 59 breaking changes to the SDK surface.
    - Property `public_worker_compensation.per` type changed from `public_pay_rate_per & unknown` to `public_pay_rate_per`.
    - Property `public_company.businessAddress` type changed from `public_company_address & unknown` to `public_company_address`.
    - Property `public_company.mailingAddress` type changed from `public_company_address & unknown` to `public_company_address`.
    - Property `public_percentage_pay_split.status` type changed from `public_pay_split_status & unknown` to `public_pay_split_status`.
    - Property `public_amount_pay_split.status` type changed from `public_pay_split_status & unknown` to `public_pay_split_status`.
    - Property `public_payroll_summary.type` type changed from `public_payroll_type & unknown` to `public_payroll_type`.
    - Property `public_payroll_summary.subtype` type changed from `public_payroll_subtype & unknown` to `public_payroll_subtype`.
    - Property `public_payroll_summary.status` type changed from `public_payroll_status & unknown` to `public_payroll_status`.
    - Property `public_payroll_summary.fundingCurrency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_payroll_summary.payPeriod` type changed from `public_pay_period & unknown` to `public_pay_period`.
    - Property `public_payroll_summary.totals` type changed from `public_funding_payroll_totals & unknown` to `public_funding_payroll_totals`.
    - Property `public_payroll_detail.type` type changed from `public_payroll_type & unknown` to `public_payroll_type`.
    - Property `public_payroll_detail.subtype` type changed from `public_payroll_subtype & unknown` to `public_payroll_subtype`.
    - Property `public_payroll_detail.status` type changed from `public_payroll_status & unknown` to `public_payroll_status`.
    - Property `public_payroll_detail.fundingCurrency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_payroll_detail.payPeriod` type changed from `public_pay_period & unknown` to `public_pay_period`.
    - Property `public_payroll_detail.totals` type changed from `public_payroll_detail_totals & unknown` to `public_payroll_detail_totals`.
    - Property `public_payroll_detail.fundingMethod` type changed from `public_payroll_funding_method & unknown` to `public_payroll_funding_method`.
    - Property `public_payroll_detail.timeline` type changed from `public_payroll_timeline & unknown` to `public_payroll_timeline`.
    - Property `public_paycheck_payroll.type` type changed from `public_payroll_type & unknown` to `public_payroll_type`.
    - Property `public_paycheck_payroll.subtype` type changed from `public_payroll_subtype & unknown` to `public_payroll_subtype`.
    - Property `public_paycheck_payroll.status` type changed from `public_payroll_status & unknown` to `public_payroll_status`.
    - Property `public_paycheck_payroll.fundingCurrency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_paycheck_payroll.payPeriod` type changed from `public_pay_period & unknown` to `public_pay_period`.
    - Property `public_paycheck_summary_currency_totals.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_paycheck_summary_totals.inFundingCurrency` type changed from `public_paycheck_summary_currency_totals & unknown` to `public_paycheck_summary_currency_totals`.
    - Property `public_paycheck_summary.payroll` type changed from `public_paycheck_payroll & unknown` to `public_paycheck_payroll`.
    - Property `public_paycheck_summary.worker` type changed from `public_paycheck_worker & unknown` to `public_paycheck_worker`.
    - Property `public_paycheck_summary.status` type changed from `public_paycheck_status & unknown` to `public_paycheck_status`.
    - Property `public_paycheck_summary.paymentMethod` type changed from `public_paycheck_payment_method & unknown` to `public_paycheck_payment_method`.
    - Property `public_paycheck_summary.totals` type changed from `public_paycheck_summary_totals & unknown` to `public_paycheck_summary_totals`.
    - Property `public_paycheck_currency_totals.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_paycheck_detail_totals.inFundingCurrency` type changed from `public_paycheck_currency_totals & unknown` to `public_paycheck_currency_totals`.
    - Property `public_paycheck_year_to_date_money_amount.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_paycheck_year_to_date_money_amount_1.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_paycheck_year_to_date_money_amount_2.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_paycheck_year_to_date_money_amount_3.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_paycheck_year_to_date_money_amount_4.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_paycheck_year_to_date_money_amount_5.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_exchange_rate.fromCurrency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_exchange_rate.toCurrency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_exchange_rate.rate` type changed from `public_exchange_rate_value & unknown` to `public_exchange_rate_value`.
    - Property `public_signed_payroll_money_amount.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_hourly_rate.amount` type changed from `public_hourly_rate_amount & unknown` to `public_hourly_rate_amount`.
    - Property `public_hourly_rate.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_payroll_money_amount.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_paycheck_source_rate.amount` type changed from `public_payroll_money_amount & unknown` to `public_payroll_money_amount`.
    - Property `public_payroll_money_amount_1.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_payroll_money_amount_2.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_paycheck_deduction.taxTreatment` type changed from `public_paycheck_deduction_tax_treatment & unknown` to `public_paycheck_deduction_tax_treatment`.
    - Property `public_payroll_money_amount_3.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_payroll_money_amount_4.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_signed_payroll_money_amount_1.currency` type changed from `public_payroll_currency & unknown` to `public_payroll_currency`.
    - Property `public_paycheck_tax.payer` type changed from `public_tax_payer & unknown` to `public_tax_payer`.
    - Property `public_paycheck_detail.payroll` type changed from `public_paycheck_payroll & unknown` to `public_paycheck_payroll`.
    - Property `public_paycheck_detail.worker` type changed from `public_paycheck_worker & unknown` to `public_paycheck_worker`.
    - Property `public_paycheck_detail.status` type changed from `public_paycheck_status & unknown` to `public_paycheck_status`.
    - Property `public_paycheck_detail.paymentMethod` type changed from `public_paycheck_payment_method & unknown` to `public_paycheck_payment_method`.
    - Property `public_paycheck_detail.totals` type changed from `public_paycheck_detail_totals & unknown` to `public_paycheck_detail_totals`.
* **api:** 4 breaking changes to the SDK surface.
    - Property `public_benefit_deduction.type` shape changed (`enum(medical | dental | vision | &)`).
    - Schema `benefit_deduction_write_type` shape changed.
    - Property `public_benefit_deduction_1.type` shape changed (`enum(medical | dental | vision | &)`).
    - Property `public_paycheck_benefit.type` shape changed (`enum(medical | dental | vision | &) | null`).
* **api:** 72 breaking changes to the SDK surface.
    - Property `public_currency_money_amount.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_currency_money_amount_1.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_currency_money_amount_2.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_currency_money_amount_3.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_currency_money_amount_4.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_currency_money_amount_5.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_currency_money_amount_6.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_funding_payroll_totals.netPay` type changed from `public_currency_money_amount_1 | null` to `public_signed_currency_money_amount | null`.
    - Property `public_funding_payroll_totals.reimbursements` type changed from `public_currency_money_amount_2` to `public_currency_money_amount_1`.
    - Property `public_funding_payroll_totals.workerTaxes` type changed from `public_currency_money_amount_3` to `public_signed_currency_money_amount_1`.
    - Property `public_funding_payroll_totals.employerTaxes` type changed from `public_currency_money_amount_4` to `public_signed_currency_money_amount_2`.
    - Property `public_funding_payroll_totals.preTaxDeductions` type changed from `public_currency_money_amount_5` to `public_currency_money_amount_2`.
    - Property `public_funding_payroll_totals.postTaxDeductions` type changed from `public_currency_money_amount_6` to `public_currency_money_amount_3`.
    - Property `public_funding_payroll_totals.workerBenefitContributions` type changed from `public_currency_money_amount_7` to `public_currency_money_amount_4`.
    - Property `public_funding_payroll_totals.employerBenefitContributions` type changed from `public_currency_money_amount_8` to `public_currency_money_amount_5`.
    - Property `public_funding_payroll_totals.transactionFees` type changed from `public_currency_money_amount_9` to `public_currency_money_amount_6`.
    - Property `public_funding_payroll_totals.totalCost` type changed from `public_currency_money_amount_10` to `public_signed_currency_money_amount_3`.
    - Property `public_payroll_detail_totals.cashRequirement` type changed from `public_currency_money_amount_11 | null` to `public_signed_currency_money_amount_4 | null`.
    - Property `public_payroll_detail_totals.netPay` type changed from `public_currency_money_amount_1 | null` to `public_signed_currency_money_amount | null`.
    - Property `public_payroll_detail_totals.reimbursements` type changed from `public_currency_money_amount_2` to `public_currency_money_amount_1`.
    - Property `public_payroll_detail_totals.workerTaxes` type changed from `public_currency_money_amount_3` to `public_signed_currency_money_amount_1`.
    - Property `public_payroll_detail_totals.employerTaxes` type changed from `public_currency_money_amount_4` to `public_signed_currency_money_amount_2`.
    - Property `public_payroll_detail_totals.preTaxDeductions` type changed from `public_currency_money_amount_5` to `public_currency_money_amount_2`.
    - Property `public_payroll_detail_totals.postTaxDeductions` type changed from `public_currency_money_amount_6` to `public_currency_money_amount_3`.
    - Property `public_payroll_detail_totals.workerBenefitContributions` type changed from `public_currency_money_amount_7` to `public_currency_money_amount_4`.
    - Property `public_payroll_detail_totals.employerBenefitContributions` type changed from `public_currency_money_amount_8` to `public_currency_money_amount_5`.
    - Property `public_payroll_detail_totals.transactionFees` type changed from `public_currency_money_amount_9` to `public_currency_money_amount_6`.
    - Property `public_payroll_detail_totals.totalCost` type changed from `public_currency_money_amount_10` to `public_signed_currency_money_amount_3`.
    - Property `public_paycheck_summary_currency_totals.netPay` type changed from `public_currency_money_amount_12 | null` to `public_signed_currency_money_amount_5 | null`.
    - Property `public_currency_money_amount_7.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_currency_money_amount_8.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_currency_money_amount_9.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_currency_money_amount_10.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_currency_money_amount_11.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_currency_money_amount_12.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_paycheck_currency_totals.grossPay` type changed from `public_currency_money_amount_13` to `public_currency_money_amount_7`.
    - Property `public_paycheck_currency_totals.netPay` type changed from `public_currency_money_amount_12 | null` to `public_signed_currency_money_amount_5 | null`.
    - Property `public_paycheck_currency_totals.reimbursements` type changed from `public_currency_money_amount_14` to `public_currency_money_amount_8`.
    - Property `public_paycheck_currency_totals.workerTaxes` type changed from `public_currency_money_amount_15` to `public_signed_currency_money_amount_6`.
    - Property `public_paycheck_currency_totals.employerTaxes` type changed from `public_currency_money_amount_16` to `public_signed_currency_money_amount_7`.
    - Property `public_paycheck_currency_totals.preTaxDeductions` type changed from `public_currency_money_amount_17` to `public_currency_money_amount_9`.
    - Property `public_paycheck_currency_totals.postTaxDeductions` type changed from `public_currency_money_amount_18` to `public_currency_money_amount_10`.
    - Property `public_paycheck_currency_totals.workerBenefitContributions` type changed from `public_currency_money_amount_19` to `public_currency_money_amount_11`.
    - Property `public_paycheck_currency_totals.employerBenefitContributions` type changed from `public_currency_money_amount_20` to `public_currency_money_amount_12`.
    - Property `public_paycheck_year_to_date_money_amount.amount` validation changed (`minimum` none ’ `-9007199254740991`, `maximum` none ’ `9007199254740991`).
    - Property `public_paycheck_year_to_date_money_amount_1.amount` validation changed (`minimum` none ’ `-9007199254740991`, `maximum` none ’ `9007199254740991`).
    - Property `public_paycheck_year_to_date_money_amount_2.amount` validation changed (`minimum` none ’ `-9007199254740991`, `maximum` none ’ `9007199254740991`).
    - Property `public_paycheck_year_to_date_money_amount_3.amount` validation changed (`minimum` none ’ `-9007199254740991`, `maximum` none ’ `9007199254740991`).
    - Property `public_paycheck_year_to_date_money_amount_4.amount` validation changed (`minimum` none ’ `-9007199254740991`, `maximum` none ’ `9007199254740991`).
    - Property `public_paycheck_year_to_date_money_amount_5.amount` validation changed (`minimum` none ’ `-9007199254740991`, `maximum` none ’ `9007199254740991`).
    - Property `public_payroll_money_amount.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_paycheck_source_rate.amount` type changed from `public_payroll_money_amount_1 & unknown` to `public_payroll_money_amount & unknown`.
    - Property `public_paycheck_earning.amount` type changed from `public_payroll_money_amount` to `public_signed_payroll_money_amount`.
    - Property `public_payroll_money_amount_1.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_paycheck_reimbursement.amount` type changed from `public_payroll_money_amount_2` to `public_payroll_money_amount_1`.
    - Property `public_payroll_money_amount_2.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_paycheck_deduction.amount` type changed from `public_payroll_money_amount_3` to `public_payroll_money_amount_2`.
    - Property `public_payroll_money_amount_3.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_payroll_money_amount_4.amount` validation changed (`maximum` none ’ `9007199254740991`).
    - Property `public_paycheck_benefit.workerContribution` type changed from `public_payroll_money_amount_4` to `public_payroll_money_amount_3`.
    - Property `public_paycheck_benefit.employerContribution` type changed from `public_payroll_money_amount_5` to `public_payroll_money_amount_4`.
    - Property `public_paycheck_tax.amount` type changed from `public_payroll_money_amount_6` to `public_signed_payroll_money_amount_1`.
    - Removed schema `public_currency_money_amount_13`.
    - Removed schema `public_currency_money_amount_14`.
    - Removed schema `public_currency_money_amount_15`.
    - Removed schema `public_currency_money_amount_16`.
    - Removed schema `public_currency_money_amount_17`.
    - Removed schema `public_currency_money_amount_18`.
    - Removed schema `public_currency_money_amount_19`.
    - Removed schema `public_currency_money_amount_20`.
    - Removed schema `public_payroll_money_amount_5`.
    - Removed schema `public_payroll_money_amount_6`.
* **api:** 262 breaking changes to the SDK surface.
    - `401` error response of `benefits.healthPlans.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `benefits.healthPlans.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `benefits.healthPlans.get` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `benefits.healthPlans.get` changed from `health_plan_not_found_error_encoded` to `application/json`.
    - `429` error response of `benefits.healthPlans.get` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `benefits.retirementPlans.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `benefits.retirementPlans.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `benefits.retirementPlans.create` changed from `invalid_benefit_input_error_encoded` to `application/json`.
    - `401` error response of `benefits.retirementPlans.create` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `409` error response of `benefits.retirementPlans.create` changed from `benefit_conflict_error_encoded` to `application/json`.
    - `429` error response of `benefits.retirementPlans.create` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `benefits.retirementPlans.get` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `benefits.retirementPlans.get` changed from `retirement_plan_not_found_error_encoded` to `application/json`.
    - `429` error response of `benefits.retirementPlans.get` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `benefits.retirementPlans.update` changed from `invalid_benefit_input_error_encoded` to `application/json`.
    - `401` error response of `benefits.retirementPlans.update` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `benefits.retirementPlans.update` changed from `retirement_plan_not_found_error_encoded` to `application/json`.
    - `409` error response of `benefits.retirementPlans.update` changed from `benefit_conflict_error_encoded` to `application/json`.
    - `429` error response of `benefits.retirementPlans.update` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `benefits.deductions.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `benefits.deductions.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `benefits.deductions.create` changed from `invalid_benefit_input_error_encoded` to `application/json`.
    - `401` error response of `benefits.deductions.create` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `409` error response of `benefits.deductions.create` changed from `benefit_conflict_error_encoded` to `application/json`.
    - `429` error response of `benefits.deductions.create` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `benefits.deductions.get` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `benefits.deductions.get` changed from `benefit_deduction_not_found_error_encoded` to `application/json`.
    - `429` error response of `benefits.deductions.get` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `benefits.deductions.update` changed from `invalid_benefit_input_error_encoded` to `application/json`.
    - `401` error response of `benefits.deductions.update` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `409` error response of `benefits.deductions.update` changed from `benefit_conflict_error_encoded` to `application/json`.
    - `429` error response of `benefits.deductions.update` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `company.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `company.list` changed from `company_not_found_error_encoded` to `application/json`.
    - `429` error response of `company.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `customFields.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `customFields.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `customFields.create` changed from `invalid_custom_field_operation_error_encoded` to `application/json`.
    - `401` error response of `customFields.create` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `customFields.create` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `customFields.get` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `customFields.get` changed from `custom_field_not_found_error_encoded` to `application/json`.
    - `429` error response of `customFields.get` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `customFields.update` changed from `invalid_custom_field_operation_error_encoded` to `application/json`.
    - `401` error response of `customFields.update` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `customFields.update` changed from `custom_field_not_found_error_encoded` to `application/json`.
    - `409` error response of `customFields.update` changed from `custom_field_already_exists_error_encoded` to `application/json`.
    - `429` error response of `customFields.update` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `customFields.archive` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `customFields.archive` changed from `custom_field_not_found_error_encoded` to `application/json`.
    - `429` error response of `customFields.archive` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `customFields.createOption` changed from `invalid_custom_field_operation_error_encoded` to `application/json`.
    - `401` error response of `customFields.createOption` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `customFields.createOption` changed from `custom_field_not_found_error_encoded` to `application/json`.
    - `409` error response of `customFields.createOption` changed from `custom_field_option_already_exists_error_encoded` to `application/json`.
    - `429` error response of `customFields.createOption` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `customFields.updateOption` changed from `invalid_custom_field_operation_error_encoded` to `application/json`.
    - `401` error response of `customFields.updateOption` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `customFields.updateOption` changed from `custom_field_option_not_found_error_encoded` to `application/json`.
    - `409` error response of `customFields.updateOption` changed from `custom_field_option_already_exists_error_encoded` to `application/json`.
    - `429` error response of `customFields.updateOption` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `customFields.deleteOption` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `customFields.deleteOption` changed from `custom_field_option_not_found_error_encoded` to `application/json`.
    - `409` error response of `customFields.deleteOption` changed from `custom_field_option_in_use_error_encoded` to `application/json`.
    - `429` error response of `customFields.deleteOption` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `customFields.archiveOption` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `customFields.archiveOption` changed from `custom_field_option_not_found_error_encoded` to `application/json`.
    - `429` error response of `customFields.archiveOption` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `customFields.listValues` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `customFields.listValues` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `customFields.upsertValue` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `customFields.upsertValue` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `customFields.clearValue` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `customFields.clearValue` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `departments.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `departments.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `departments.create` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `409` error response of `departments.create` changed from `department_already_exists_encoded` to `application/json`.
    - `429` error response of `departments.create` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `departments.update` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `departments.update` changed from `department_not_found_encoded` to `application/json`.
    - `409` error response of `departments.update` changed from `department_already_exists_encoded` to `application/json`.
    - `429` error response of `departments.update` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `i9Verifications.list` changed from `invalid_i9_verification_query_encoded` to `application/json`.
    - `401` error response of `i9Verifications.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `i9Verifications.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `i9Verifications.get` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `i9Verifications.get` changed from `i9_verification_not_found_encoded` to `application/json`.
    - `429` error response of `i9Verifications.get` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `bankAccounts.list` changed from `invalid_bank_account_query_encoded` to `application/json`.
    - `401` error response of `bankAccounts.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `bankAccounts.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `bankAccounts.get` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `bankAccounts.get` changed from `bank_account_not_found_encoded` to `application/json`.
    - `429` error response of `bankAccounts.get` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `levels.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `levels.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `offers.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `offers.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `offers.create` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `offers.create` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `offers.void` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `offers.void` changed from `offer_not_found_error_encoded` to `application/json`.
    - `409` error response of `offers.void` changed from `invalid_offer_status_error_encoded` to `application/json`.
    - `429` error response of `offers.void` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `offers.extendDeadline` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `offers.extendDeadline` changed from `offer_not_found_error_encoded` to `application/json`.
    - `409` error response of `offers.extendDeadline` changed from `invalid_offer_status_error_encoded` to `application/json`.
    - `422` error response of `offers.extendDeadline` changed from `invalid_expiration_time_error_encoded` to `application/json`.
    - `429` error response of `offers.extendDeadline` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `offers.resend` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `offers.resend` changed from `offer_not_found_error_encoded` to `application/json`.
    - `422` error response of `offers.resend` changed from `invalid_eor_offer_encoded` to `application/json`.
    - `429` error response of `offers.resend` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `payRates.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `payRates.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `payRates.get` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `payRates.get` changed from `pay_rate_not_found_error_encoded` to `application/json`.
    - `429` error response of `payRates.get` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `payRates.regular.create` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `payRates.regular.create` changed from `public_pay_rate_worker_not_found_error_encoded` to `application/json`.
    - `429` error response of `payRates.regular.create` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `payRates.regular.delete` changed from `pay_rate_delete_effective_date_not_future_encoded` to `application/json`.
    - `401` error response of `payRates.regular.delete` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `payRates.regular.delete` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `paySplits.list` changed from `invalid_pay_split_query_encoded` to `application/json`.
    - `401` error response of `paySplits.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `paySplits.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `paySplits.get` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `paySplits.get` changed from `pay_split_not_found_encoded` to `application/json`.
    - `429` error response of `paySplits.get` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `payroll.list` changed from `invalid_payroll_query_error_encoded` to `application/json`.
    - `401` error response of `payroll.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `payroll.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `payroll.get` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `payroll.get` changed from `payroll_not_found_error_encoded` to `application/json`.
    - `429` error response of `payroll.get` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `payroll.listPaychecks` changed from `invalid_payroll_query_error_encoded` to `application/json`.
    - `401` error response of `payroll.listPaychecks` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `payroll.listPaychecks` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `payroll.getPaycheck` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `payroll.getPaycheck` changed from `paycheck_not_found_error_encoded` to `application/json`.
    - `429` error response of `payroll.getPaycheck` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `timeOff.listAssignments` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `timeOff.listAssignments` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `timeOff.listBalances` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `timeOff.listBalances` changed from `time_off_policy_not_found_encoded` to `application/json`.
    - `429` error response of `timeOff.listBalances` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `timeOff.listRequests` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `timeOff.listRequests` changed from `time_off_request_not_found_error_encoded` to `application/json`.
    - `429` error response of `timeOff.listRequests` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `timeOff.policies.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `timeOff.policies.list` changed from `time_off_policy_not_found_encoded` to `application/json`.
    - `429` error response of `timeOff.policies.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `timeOff.policies.get` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `timeOff.policies.get` changed from `time_off_policy_not_found_encoded` to `application/json`.
    - `429` error response of `timeOff.policies.get` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `workers.update` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `workers.update` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `workers.get` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `workers.get` changed from `worker_not_found_error_encoded` to `application/json`.
    - `429` error response of `workers.get` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `workers.delete` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `workers.delete` changed from `worker_not_found_error_encoded` to `application/json`.
    - `409` error response of `workers.delete` changed from `cannot_delete_worker_encoded` to `application/json`.
    - `429` error response of `workers.delete` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `workers.revealSsn` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `workers.revealSsn` changed from `worker_not_found_error_encoded` to `application/json`.
    - `429` error response of `workers.revealSsn` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `workers.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `workers.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `workers.createEmployee` changed from `state_registration_required_encoded` to `application/json`.
    - `401` error response of `workers.createEmployee` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `workers.createEmployee` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `workers.createContractor` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `workers.createContractor` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `workers.invite` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `workers.invite` changed from `worker_not_found_error_encoded` to `application/json`.
    - `429` error response of `workers.invite` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `workplaces.list` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `429` error response of `workplaces.list` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `400` error response of `workplaces.create` changed from `address_invalid_encoded` to `application/json`.
    - `401` error response of `workplaces.create` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `409` error response of `workplaces.create` changed from `workplace_already_exists_encoded` to `application/json`.
    - `429` error response of `workplaces.create` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - `401` error response of `workplaces.update` changed from `api_key_unauthorized_encoded` to `application/json`.
    - `404` error response of `workplaces.update` changed from `workplace_not_found_encoded` to `application/json`.
    - `409` error response of `workplaces.update` changed from `workplace_already_exists_encoded` to `application/json`.
    - `429` error response of `workplaces.update` changed from `rate_limit_exceeded_encoded` to `application/json`.
    - Schema `public_payroll_subtype` shape changed.
    - Removed schema `effect_http_api_error_internal_server_error_encoded`.
    - Removed schema `api_key_unauthorized_encoded`.
    - Removed schema `rate_limit_exceeded_encoded`.
    - Removed schema `missing_required_company_permissions_encoded`.
    - Removed schema `api_not_enabled_encoded`.
    - Removed schema `health_plan_not_found_error_encoded`.
    - Removed schema `retirement_plan_not_found_error_encoded`.
    - Removed schema `benefit_deduction_not_found_error_encoded`.
    - Removed schema `benefit_write_not_allowed_error_encoded`.
    - Removed schema `benefit_conflict_error_encoded`.
    - Removed schema `invalid_benefit_input_error_encoded`.
    - Removed schema `worker_not_found_error_encoded`.
    - Removed schema `company_not_found_error_encoded`.
    - Removed schema `custom_field_already_exists_error_encoded`.
    - Removed schema `custom_field_option_already_exists_error_encoded`.
    - Removed schema `invalid_custom_field_operation_error_encoded`.
    - Removed schema `custom_field_not_found_error_encoded`.
    - Removed schema `custom_field_option_not_found_error_encoded`.
    - Removed schema `custom_field_option_in_use_error_encoded`.
    - Removed schema `custom_field_worker_not_found_error_encoded`.
    - Removed schema `invalid_custom_field_value_error_encoded`.
    - Removed schema `department_already_exists_encoded`.
    - Removed schema `department_not_found_encoded`.
    - Removed schema `invalid_i9_verification_query_encoded`.
    - Removed schema `i9_verification_not_found_encoded`.
    - Removed schema `invalid_bank_account_query_encoded`.
    - Removed schema `bank_account_not_found_encoded`.
    - Removed schema `job_levels_not_enabled_encoded`.
    - Removed schema `invalid_expiration_time_error_encoded`.
    - Removed schema `offer_background_check_work_location_required_encoded`.
    - Removed schema `workplace_not_found_encoded`.
    - Removed schema `manager_not_found_error_encoded`.
    - Removed schema `level_not_found_encoded`.
    - Removed schema `offer_not_found_error_encoded`.
    - Removed schema `invalid_offer_status_error_encoded`.
    - Removed schema `eor_offer_unavailable_encoded`.
    - Removed schema `invalid_eor_offer_encoded`.
    - Removed schema `pay_rate_not_found_error_encoded`.
    - Removed schema `public_pay_rate_worker_not_found_error_encoded`.
    - Removed schema `pay_rate_future_rate_already_exists_encoded`.
    - Removed schema `pay_rate_inactive_effective_date_mismatch_encoded`.
    - Removed schema `pay_rate_effective_date_before_start_encoded`.
    - Removed schema `pay_rate_hours_submission_required_encoded`.
    - Removed schema `pay_rate_amount_required_encoded`.
    - Removed schema `pay_rate_currency_change_effective_date_invalid_encoded`.
    - Removed schema `public_regular_pay_rate_not_found_error_encoded`.
    - Removed schema `pay_rate_delete_effective_date_not_future_encoded`.
    - Removed schema `invalid_pay_split_query_encoded`.
    - Removed schema `pay_split_not_found_encoded`.
    - Removed schema `invalid_payroll_query_error_encoded`.
    - Removed schema `payroll_not_found_error_encoded`.
    - Removed schema `paycheck_not_found_error_encoded`.
    - Removed schema `time_off_policy_not_found_encoded`.
    - Removed schema `time_off_request_not_found_error_encoded`.
    - Removed schema `worker_not_found_encoded`.
    - Removed schema `manager_not_found_encoded`.
    - Removed schema `invalid_input_encoded`.
    - Removed schema `invalid_manager_encoded`.
    - Removed schema `address_invalid_encoded`.
    - Removed schema `subscription_limit_error_encoded`.
    - Removed schema `email_change_requires_auth_switch_encoded`.
    - Removed schema `worker_already_exists_error_encoded`.
    - Removed schema `worker_not_active_encoded`.
    - Removed schema `worker_not_offboarded_encoded`.
    - Removed schema `worker_home_address_required_encoded`.
    - Removed schema `payroll_setup_incomplete_encoded`.
    - Removed schema `workplace_already_exists_encoded`.
    - Removed schema `worker_update_conflict_encoded`.
    - Removed schema `pay_schedule_not_configured_encoded`.
    - Removed schema `state_registration_required_encoded`.
    - Removed schema `invalid_worker_status_error_encoded`.
    - Removed schema `cannot_delete_worker_encoded`.
* **api:** 4 breaking changes to the SDK surface.
    - Property `public_health_plan.type` shape changed (`enum(medical | dental | vision | &)`).
    - Property `public_benefit_deduction.type` shape changed (`enum(medical | dental | vision | &)`).
    - Property `public_benefit_deduction_1.type` shape changed (`enum(medical | dental | vision | &)`).
    - Property `public_paycheck_benefit.type` shape changed (`enum(medical | dental | vision | &) | null`).
* **api:** 4 breaking changes to the SDK surface.
    - Property `public_health_plan.type` shape changed (`enum(medical | dental | vision | &)`).
    - Property `public_benefit_deduction.type` shape changed (`enum(medical | dental | vision | &)`).
    - Property `public_benefit_deduction_1.type` shape changed (`enum(medical | dental | vision | &)`).
    - Property `public_paycheck_benefit.type` shape changed (`enum(medical | dental | vision | &) | null`).
* **api:** Schema `public_retirement_plan_provider` shape changed.
* **api:** `409` error response of `offers.resend` changed from `invalid_offer_status_error_encoded` to `application/json`.
* **api:** Property `public_paycheck_earning.type` shape changed (`enum(hourly | salaried | overtime | &)`).
* **api:** Property `bank_account_not_found_encoded.id` type changed from `string` to `string | string | string`.
* **api:** 11 breaking changes to the SDK surface.
    - Schema `public_payroll_status` shape changed.
    - Property `public_funding_payroll_totals.netPay` type changed from `public_currency_money_amount_1` to `public_currency_money_amount_1 | null`.
    - Property `public_payroll_detail_totals.netPay` type changed from `public_currency_money_amount_1` to `public_currency_money_amount_1 | null`.
    - Property `public_paycheck_summary_currency_totals.netPay` type changed from `public_currency_money_amount_12` to `public_currency_money_amount_12 | null`.
    - Property `public_paycheck_currency_totals.netPay` type changed from `public_currency_money_amount_12` to `public_currency_money_amount_12 | null`.
    - Added required property `public_paycheck_earning.sourceRate`.
    - Property `public_paycheck_reimbursement.amount` type changed from `public_payroll_money_amount_1` to `public_payroll_money_amount_2`.
    - Property `public_paycheck_deduction.amount` type changed from `public_payroll_money_amount_2` to `public_payroll_money_amount_3`.
    - Property `public_paycheck_benefit.workerContribution` type changed from `public_payroll_money_amount_3` to `public_payroll_money_amount_4`.
    - Property `public_paycheck_benefit.employerContribution` type changed from `public_payroll_money_amount_4` to `public_payroll_money_amount_5`.
    - Property `public_paycheck_tax.amount` type changed from `public_payroll_money_amount_5` to `public_payroll_money_amount_6`.
* **api:** Property `public_paycheck_worker.workerType` shape changed (`enum(us_w2 | us_1099 | global_contractor | &)`).
* **api:** Added required property `public_paycheck_detail.yearToDate`.
* **api:** Removed operation `payroll.retrievePaycheck` (`GET /v1/paychecks/{id}`).
* **api:** 28 breaking changes to the SDK surface.
    - Removed operation `benefits.createDeduction` (`POST /v1/benefits/deductions`).
    - Removed operation `benefits.updateDeduction` (`PATCH /v1/benefits/deductions/{id}`).
    - Removed operation `benefits.createRetirementPlan` (`POST /v1/benefits/retirement_plans`).
    - Removed operation `benefits.updateRetirementPlan` (`PATCH /v1/benefits/retirement_plans/{id}`).
    - Removed operation `payroll.getPaycheck` (`GET /v1/paychecks/{id}`).
    - Removed operation `i9Verifications.retrieve` (`GET /v1/i9_verifications/{id}`).
    - Removed webhook `TimeOffRequestCreated` (`time_off.request.created`).
    - Removed webhook `TimeOffRequestReviewed` (`time_off.request.reviewed`).
    - Removed webhook `TimeOffRequestDeleted` (`time_off.request.deleted`).
    - Removed webhook `TimeOffBalanceAdjusted` (`time_off.balance.adjusted`).
    - Removed webhook `WorkerCreated` (`worker.created`).
    - Removed webhook `WorkerUpdated` (`worker.updated`).
    - Removed webhook `WorkerDeleted` (`worker.deleted`).
    - Removed webhook `WorkerInviteSent` (`worker.invite_sent`).
    - Removed webhook `WorkerInviteAccepted` (`worker.invite_accepted`).
    - Removed webhook `WorkerOnboardingCompleted` (`worker.onboarding_completed`).
    - Removed webhook `WorkerOffboardingStarted` (`worker.offboarding_started`).
    - Removed webhook `WorkerOffboarded` (`worker.offboarded`).
    - Removed webhook `WorkerReactivated` (`worker.reactivated`).
    - Removed webhook `OfferCreated` (`offer.created`).
    - Removed webhook `OfferSignatureRequested` (`offer.signature_requested`).
    - Removed webhook `OfferSent` (`offer.sent`).
    - Removed webhook `OfferViewed` (`offer.viewed`).
    - Removed webhook `OfferAccepted` (`offer.accepted`).
    - Removed webhook `OfferVoided` (`offer.voided`).
    - Removed webhook `OfferExpired` (`offer.expired`).
    - Removed webhook `PayRateCreated` (`pay_rate.created`).
    - Removed webhook `PayRateDeleted` (`pay_rate.deleted`).
* **api:** 55 breaking changes to the SDK surface.
    - Property `public_worker_compensation.per` type changed from `public_pay_rate_per & string` to `public_pay_rate_per & unknown`.
    - Property `public_payroll_summary.type` type changed from `public_payroll_type & string` to `public_payroll_type & unknown`.
    - Property `public_payroll_summary.subtype` type changed from `public_payroll_subtype & string` to `public_payroll_subtype & unknown`.
    - Property `public_payroll_summary.status` type changed from `public_payroll_status & string` to `public_payroll_status & unknown`.
    - Property `public_payroll_summary.fundingCurrency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_payroll_summary.payPeriod` type changed from `public_pay_period & string` to `public_pay_period & unknown`.
    - Property `public_payroll_summary.totals` type changed from `public_funding_payroll_totals & string` to `public_funding_payroll_totals & unknown`.
    - Property `public_payroll_detail.type` type changed from `public_payroll_type & string` to `public_payroll_type & unknown`.
    - Property `public_payroll_detail.subtype` type changed from `public_payroll_subtype & string` to `public_payroll_subtype & unknown`.
    - Property `public_payroll_detail.status` type changed from `public_payroll_status & string` to `public_payroll_status & unknown`.
    - Property `public_payroll_detail.fundingCurrency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_payroll_detail.payPeriod` type changed from `public_pay_period & string` to `public_pay_period & unknown`.
    - Property `public_payroll_detail.totals` type changed from `public_payroll_detail_totals & string` to `public_payroll_detail_totals & unknown`.
    - Property `public_payroll_detail.fundingMethod` type changed from `public_payroll_funding_method & string` to `public_payroll_funding_method & unknown`.
    - Property `public_paycheck_payroll.type` type changed from `public_payroll_type & string` to `public_payroll_type & unknown`.
    - Property `public_paycheck_payroll.subtype` type changed from `public_payroll_subtype & string` to `public_payroll_subtype & unknown`.
    - Property `public_paycheck_payroll.status` type changed from `public_payroll_status & string` to `public_payroll_status & unknown`.
    - Property `public_paycheck_payroll.fundingCurrency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_paycheck_payroll.payPeriod` type changed from `public_pay_period & string` to `public_pay_period & unknown`.
    - Property `public_paycheck_summary_currency_totals.currency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_paycheck_summary_totals.byCurrency` type changed from `string` to `unknown`.
    - Property `public_paycheck_summary_totals.inFundingCurrency` type changed from `public_paycheck_summary_currency_totals & string` to `public_paycheck_summary_currency_totals & unknown`.
    - Property `public_paycheck_summary.payroll` type changed from `public_paycheck_payroll & string` to `public_paycheck_payroll & unknown`.
    - Property `public_paycheck_summary.worker` type changed from `public_paycheck_worker & string` to `public_paycheck_worker & unknown`.
    - Property `public_paycheck_summary.status` type changed from `public_paycheck_status & string` to `public_paycheck_status & unknown`.
    - Property `public_paycheck_summary.paymentMethod` type changed from `public_paycheck_payment_method & string` to `public_paycheck_payment_method & unknown`.
    - Property `public_paycheck_summary.totals` type changed from `public_paycheck_summary_totals & string` to `public_paycheck_summary_totals & unknown`.
    - Property `public_paycheck_list.data` type changed from `string` to `unknown`.
    - Property `public_paycheck_currency_totals.currency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_paycheck_detail_totals.byCurrency` type changed from `string` to `unknown`.
    - Property `public_paycheck_detail_totals.inFundingCurrency` type changed from `public_paycheck_currency_totals & string` to `public_paycheck_currency_totals & unknown`.
    - Property `public_exchange_rate.fromCurrency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_exchange_rate.toCurrency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_exchange_rate.rate` type changed from `public_exchange_rate_value & string` to `public_exchange_rate_value & unknown`.
    - Property `public_payroll_money_amount.currency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_hourly_rate.amount` type changed from `public_hourly_rate_amount & string` to `public_hourly_rate_amount & unknown`.
    - Property `public_hourly_rate.currency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_payroll_money_amount_1.currency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_payroll_money_amount_2.currency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_paycheck_deduction.taxTreatment` type changed from `public_paycheck_deduction_tax_treatment & string` to `public_paycheck_deduction_tax_treatment & unknown`.
    - Property `public_payroll_money_amount_3.currency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_payroll_money_amount_4.currency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_payroll_money_amount_5.currency` type changed from `public_payroll_currency & string` to `public_payroll_currency & unknown`.
    - Property `public_paycheck_tax.payer` type changed from `public_tax_payer & string` to `public_tax_payer & unknown`.
    - Property `public_paycheck_detail.payroll` type changed from `public_paycheck_payroll & string` to `public_paycheck_payroll & unknown`.
    - Property `public_paycheck_detail.worker` type changed from `public_paycheck_worker & string` to `public_paycheck_worker & unknown`.
    - Property `public_paycheck_detail.status` type changed from `public_paycheck_status & string` to `public_paycheck_status & unknown`.
    - Property `public_paycheck_detail.paymentMethod` type changed from `public_paycheck_payment_method & string` to `public_paycheck_payment_method & unknown`.
    - Property `public_paycheck_detail.totals` type changed from `public_paycheck_detail_totals & string` to `public_paycheck_detail_totals & unknown`.
    - Property `public_paycheck_detail.exchangeRates` type changed from `string` to `unknown`.
    - Property `public_paycheck_detail.earnings` type changed from `string` to `unknown`.
    - Property `public_paycheck_detail.reimbursements` type changed from `string` to `unknown`.
    - Property `public_paycheck_detail.deductions` type changed from `string` to `unknown`.
    - Property `public_paycheck_detail.benefits` type changed from `string` to `unknown`.
    - Property `public_paycheck_detail.taxes` type changed from `string` to `unknown`.
* **api:** Property `public_paycheck_earning.type` type changed from `enum(hourly | salaried | overtime | &)` to `enum(hourly | salaried | overtime | &)`.
* **api:** Property `public_health_plan.type` type changed from `enum(medical | dental | vision | &)` to `enum(medical | dental | vision | &)`.
* **api:** Property `invalid_offer_status_error_encoded.status` type changed from `enum(draft | sent | accepted | &)` to `enum(draft | sent | accepted | &)`.
* **api:** Property `missing_required_company_permissions_encoded.requiredPermissions` type changed from `Array<object>` to `Array<object>`.
* **api:** Property `public_paycheck_worker.workerType` type changed from `enum(us_w2 | us_1099 | global_contractor)` to `enum(us_w2 | us_1099 | global_contractor | &)`.
* **api:** 2 breaking changes to the SDK surface.
    - Added required property `public_i9_verification.worker`.
    - Removed required property `public_i9_verification.workerId`.
* **api:** 5 breaking changes to the SDK surface.
    - Removed operation `i9Verifications.list` (`GET /v1/i9-verifications`).
    - Removed operation `i9Verifications.retrieve` (`GET /v1/i9-verifications/{id}`).
    - Removed schema `public_i9_verification`.
    - Removed schema `invalid_i9_verification_query_encoded`.
    - Removed schema `i9_verification_not_found_encoded`.
* **api:** 34 breaking changes to the SDK surface.
    - Property `public_worker_compensation.amount` type changed from `integer` to `integer`.
    - Property `public_money_amount.amount` type changed from `integer` to `integer`.
    - Property `public_pay_rate.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_1.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_2.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_3.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_4.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_5.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_6.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_7.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_8.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_9.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_10.amount` type changed from `integer` to `integer`.
    - Property `public_payroll_summary.paycheckCount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_11.amount` type changed from `integer` to `integer`.
    - Property `public_payroll_detail.paycheckCount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_12.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_13.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_14.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_15.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_16.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_17.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_18.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_19.amount` type changed from `integer` to `integer`.
    - Property `public_currency_money_amount_20.amount` type changed from `integer` to `integer`.
    - Property `public_payroll_money_amount.amount` type changed from `integer` to `integer`.
    - Property `public_paycheck_earning.hours` type changed from `number | null` to `number | null`.
    - Property `public_payroll_money_amount_1.amount` type changed from `integer` to `integer`.
    - Property `public_payroll_money_amount_2.amount` type changed from `integer` to `integer`.
    - Property `public_payroll_money_amount_3.amount` type changed from `integer` to `integer`.
    - Property `public_payroll_money_amount_4.amount` type changed from `integer` to `integer`.
    - Property `public_payroll_money_amount_5.amount` type changed from `integer` to `integer`.
    - Property `public_paycheck_detail.reportedHours` type changed from `number | null` to `number | null`.

### Features

* **api:** add body field tShirtSize on workers.update (+2 more changes) ([a6f4863](https://github.com/TeamWarp/warp-cli/commit/a6f48633d64c620705dad7530fb765e54472b46c))
* **api:** add operation benefits.createDeduction (+29 more changes) ([40a3a5d](https://github.com/TeamWarp/warp-cli/commit/40a3a5da7c90c6aea697c3e1979ddbb0a2180277))
* **api:** add operation i9Verifications.list (+4 more changes) ([a623c28](https://github.com/TeamWarp/warp-cli/commit/a623c28e68170016f5f105a01342cb98bce26ec4))
* **api:** add operation workers.revealSsn (+7 more changes) ([5077b15](https://github.com/TeamWarp/warp-cli/commit/5077b15d9f4c29ada2efa751adbb9d45b659c84a))
* **api:** add property public_i9_verification.worker (+1 more change) ([180f086](https://github.com/TeamWarp/warp-cli/commit/180f08662c485dd3cb3cccead30aa14640ff84bc))
* **api:** add schema benefit_plan_input (+1 more change) ([0822f14](https://github.com/TeamWarp/warp-cli/commit/0822f14e54feb7415dd093fc2baa3436d85b0643))
* **api:** add schema public_worker_manager ([bf1c243](https://github.com/TeamWarp/warp-cli/commit/bf1c243bbcddf6cbb51e40248d2865308bbf4f77))
* **api:** add webhook OfferSignatureRequested (+1 more change) ([d33ccad](https://github.com/TeamWarp/warp-cli/commit/d33ccad3ef8fdebd170e9defea399b259b345593))
* **api:** add webhook PayRateCreated (+2 more changes) ([64355cb](https://github.com/TeamWarp/warp-cli/commit/64355cbd99e3d2400aef6396d2aeacbc08125658))
* **api:** remove operation benefits.createDeduction (+60 more changes) ([b515bc5](https://github.com/TeamWarp/warp-cli/commit/b515bc5ddffa76220f29c8f723e9a26c3e2bad60))
* **api:** remove operation i9Verifications.list (+4 more changes) ([a23ae11](https://github.com/TeamWarp/warp-cli/commit/a23ae11ab732150d69be1aaf9c0a5bc7c3cba707))
* **api:** remove operation payroll.retrievePaycheck (+17 more changes) ([3a9fbb1](https://github.com/TeamWarp/warp-cli/commit/3a9fbb144ea0f970073fad228b9302edf797ad2b))
* **api:** update 409 error response on offers.resend (+6 more changes) ([c6bf0e5](https://github.com/TeamWarp/warp-cli/commit/c6bf0e5ad0273b87cddcf05f40af6740118283f5))
* **api:** update flags `pay-rates list --type` (+21 more changes) ([c283aa4](https://github.com/TeamWarp/warp-cli/commit/c283aa43709338ecd8d1928534f5a729f90eb5e3))
* **api:** update property bank_account_not_found_encoded.id ([45c4113](https://github.com/TeamWarp/warp-cli/commit/45c41135be8a1c98bf81ff5a3e8efccd3289e99a))
* **api:** update property public_health_plan.type ([26bf764](https://github.com/TeamWarp/warp-cli/commit/26bf76410056b2c9cd98cced62c174bc93c874de))
* **api:** update property public_health_plan.type (+3 more changes) ([20ecdab](https://github.com/TeamWarp/warp-cli/commit/20ecdabe5eb7ffd4fea61a1a35c0cd1de3af2428))
* **api:** update property public_health_plan.type (+4 more changes) ([8208621](https://github.com/TeamWarp/warp-cli/commit/8208621dc9c66a02284140d3ddecf7732bf68edd))
* **api:** update property public_paycheck_earning.type ([ed9f914](https://github.com/TeamWarp/warp-cli/commit/ed9f9147e6731bd1bc4ba4320c7df49e8e3fba4b))
* **api:** update property public_paycheck_earning.type ([06a85dd](https://github.com/TeamWarp/warp-cli/commit/06a85dd5b68d40a4eea7dafc5807d741a075bd7b))
* **api:** update schema public_payroll_status (+12 more changes) ([937d9d0](https://github.com/TeamWarp/warp-cli/commit/937d9d0b2ab830c6717988902b01ba9086c8315f))
* **api:** update schema public_retirement_plan_provider ([3ee73b4](https://github.com/TeamWarp/warp-cli/commit/3ee73b4c59e356b9f5e04c1e752fbb2d853184d6))
* **api:** update SDK surface (1 change) ([7e484ea](https://github.com/TeamWarp/warp-cli/commit/7e484ea32f46499503fd156ddd62be06a01802ca))
* **api:** update SDK surface (2 changes) ([13c16c5](https://github.com/TeamWarp/warp-cli/commit/13c16c5ae64200a476e6a0831cbdadd6952de670))
* **api:** update SDK surface (2 changes) ([367a484](https://github.com/TeamWarp/warp-cli/commit/367a48422ca138a617a9d90dbaea0c48cdfcc558))
* **api:** update SDK surface (2 changes) ([38c7d62](https://github.com/TeamWarp/warp-cli/commit/38c7d62f04bdefbe204d54fdfad2fa36dc88a382))
* **api:** update SDK surface (2 changes) ([9f85c70](https://github.com/TeamWarp/warp-cli/commit/9f85c702c8cfdef89a41c8aae7ca58201cb22115))
* **api:** update SDK surface (263 changes) ([dd543f8](https://github.com/TeamWarp/warp-cli/commit/dd543f81fa916e4723cf1fee860a4c12680cd01f))
* **api:** update SDK surface (3 changes) ([9210a7a](https://github.com/TeamWarp/warp-cli/commit/9210a7af8c836d7a4caf42236e6a7be2f31f8c5e))
* **api:** update SDK surface (35 changes) ([a32b783](https://github.com/TeamWarp/warp-cli/commit/a32b7838bf68a37c2a1322cd475417c787fa40e1))
* **api:** update SDK surface (5 changes) ([7bdcc6d](https://github.com/TeamWarp/warp-cli/commit/7bdcc6d18cffd71eed6f805a4865d73f5e188ec4))
* **api:** update SDK surface (56 changes) ([6037081](https://github.com/TeamWarp/warp-cli/commit/603708171a0a5187cfbdf510858d8830df2d791e))
* **api:** update SDK surface (60 changes) ([acf237f](https://github.com/TeamWarp/warp-cli/commit/acf237f682de5c86d7c444966d41ed076c0fbf41))
* **api:** update SDK surface (82 changes) ([0c9695a](https://github.com/TeamWarp/warp-cli/commit/0c9695aae6e0dafc212ab973a247de822a8a6c4e))
* **api:** update SDK surface (89 changes) ([5f0cca1](https://github.com/TeamWarp/warp-cli/commit/5f0cca13d0ee503b5a042b4f5f3d0cb1dab50420))
* **api:** update SDK surface (9 changes) ([85da07d](https://github.com/TeamWarp/warp-cli/commit/85da07d84dc0a63d39fdbbbb370342914528f359))


### Chores

* **api:** regenerate SDK ([fb3fa51](https://github.com/TeamWarp/warp-cli/commit/fb3fa513a57df0ef805f1100dddcdce37ceac5f1))
* **api:** regenerate SDK ([cff9d25](https://github.com/TeamWarp/warp-cli/commit/cff9d25b1f11aa7ec0b1cba97287423b14d917a8))
* **api:** regenerate SDK ([0db8b0d](https://github.com/TeamWarp/warp-cli/commit/0db8b0df85a78bd099b1f3e87c45547abeae06b0))
* **api:** regenerate SDK ([e0ae9da](https://github.com/TeamWarp/warp-cli/commit/e0ae9da28d2745d2caa3d870dd4462f785d102fb))
* **api:** regenerate SDK ([9e3aef6](https://github.com/TeamWarp/warp-cli/commit/9e3aef69ce8f1e57ce305af1fdf73876eb1d5728))
* **api:** regenerate SDK ([24a3d09](https://github.com/TeamWarp/warp-cli/commit/24a3d09c0f364fec123f589802f4fe03dc53740d))
* **api:** regenerate SDK ([7908ff1](https://github.com/TeamWarp/warp-cli/commit/7908ff11ad7eedc21483aac7d0abd280bf6e1e36))
* **api:** update generated SDK content ([28d2f20](https://github.com/TeamWarp/warp-cli/commit/28d2f206d7e7d0d9dd1211c84b99810f676af6af))
* **api:** update generated SDK content ([8d646a7](https://github.com/TeamWarp/warp-cli/commit/8d646a762958dbf32208f2a1cac7c4d375db7965))
* **api:** update generated SDK content ([36fbbe8](https://github.com/TeamWarp/warp-cli/commit/36fbbe87dc834827fcaf2e1314f97a2d2193d8db))
* **api:** update generated SDK content ([90ac22c](https://github.com/TeamWarp/warp-cli/commit/90ac22cf8d62a12b2fb3d889574f90586b4eefb5))
* **api:** update generated SDK content ([0586e02](https://github.com/TeamWarp/warp-cli/commit/0586e027b77e733fe90a67c2b7e2a790bbc64bca))
* **api:** update generated SDK content ([e38bf34](https://github.com/TeamWarp/warp-cli/commit/e38bf34ad7889895800f6f5b41bf9edd091a416e))
* **api:** update generated SDK content ([2e02765](https://github.com/TeamWarp/warp-cli/commit/2e027652397aa1277d63a8aef4e3e7b4487936e9))
* **api:** update generated SDK content ([01816d3](https://github.com/TeamWarp/warp-cli/commit/01816d3a66e18de18beee9ffde11a0887b523ab2))
* **api:** update generated SDK content ([bd5d9ac](https://github.com/TeamWarp/warp-cli/commit/bd5d9acd3daa6d065f528cf15184888783ef591c))
* **api:** update generated SDK content ([da584e3](https://github.com/TeamWarp/warp-cli/commit/da584e371add293327a4d1a816bf3fe1ab4183f5))
* **api:** update generated SDK content ([295009c](https://github.com/TeamWarp/warp-cli/commit/295009c389cf61b2b910b7eea6fa6d8f46091247))
* **api:** update generated SDK content ([bc9ae2b](https://github.com/TeamWarp/warp-cli/commit/bc9ae2b902fa00f4b78726954b0c18ee04777789))
* **api:** update generated SDK content ([4837186](https://github.com/TeamWarp/warp-cli/commit/4837186e864f65b09bdc91d15e1583b26eeb50d4))
* **api:** update SDK repository content ([75fb0cd](https://github.com/TeamWarp/warp-cli/commit/75fb0cd3d09482883ff8dcbd13c0bd04f687e3df))
* **api:** update SDK repository content ([e897fde](https://github.com/TeamWarp/warp-cli/commit/e897fde4fedab050c18eedad9ac8624e3c42a2bf))
* **api:** update SDK repository content ([9f05e0d](https://github.com/TeamWarp/warp-cli/commit/9f05e0d77b55594f0fdee4eaf8de942e6853b39e))
* **api:** update SDK repository content ([a2a68cc](https://github.com/TeamWarp/warp-cli/commit/a2a68ccb4a9fcbb5c454ae01dab721164633fda4))
* **api:** update SDK repository content ([255d6b8](https://github.com/TeamWarp/warp-cli/commit/255d6b8ad1072e225164c939db8b850e6d0d7382))
* **api:** update SDK repository content ([ac08b8d](https://github.com/TeamWarp/warp-cli/commit/ac08b8d4e0972111edf6f27c18723fd2e41797c5))

---
The semver version number is based on included commit messages. To release a specific version,
edit this pull request title to `release: 1.2.3`  Scalar re-creates this pull request at that
version, so wait for the `Release PR version` check to pass before merging.

Brought to you by [Scalar](https://scalar.com)