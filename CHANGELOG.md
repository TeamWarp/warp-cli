# Changelog

## [0.5.0](https://github.com/TeamWarp/warp-cli/compare/v0.4.0...v0.5.0) (2026-12-22)


### ⚠ BREAKING CHANGES

* **api:** flags `pay-rates list --type` — value kinds differ (unknown vs string) (review: direction-dependent; read the hunk)
* **api:** 86 breaking changes to the SDK surface.
    - flags `bank-accounts list --worker-id` — flag name differs for param `workerIds` (breaking: renamed; the old spelling no longer resolves)
    - flags `bank-accounts list --worker-id` — declared value kinds differ (array of string vs array) (breaking: changed in a way existing callers can observe)
    - flags `bank-accounts list --status` — flag name differs for param `statuses` (breaking: renamed; the old spelling no longer resolves)
    - …and 83 more breaking changes (see the commit body)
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
    - Property `public_benefit_deduction.type` shape changed (`enum(medical | dental | vision | …)`).
    - Schema `benefit_deduction_write_type` shape changed.
    - Property `public_benefit_deduction_1.type` shape changed (`enum(medical | dental | vision | …)`).
    - Property `public_paycheck_benefit.type` shape changed (`enum(medical | dental | vision | …) | null`).
* **api:** 72 breaking changes to the SDK surface.
    - Property `public_currency_money_amount.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_currency_money_amount_1.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_currency_money_amount_2.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_currency_money_amount_3.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_currency_money_amount_4.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_currency_money_amount_5.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_currency_money_amount_6.amount` validation changed (`maximum` none → `9007199254740991`).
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
    - Property `public_currency_money_amount_7.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_currency_money_amount_8.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_currency_money_amount_9.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_currency_money_amount_10.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_currency_money_amount_11.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_currency_money_amount_12.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_paycheck_currency_totals.grossPay` type changed from `public_currency_money_amount_13` to `public_currency_money_amount_7`.
    - Property `public_paycheck_currency_totals.netPay` type changed from `public_currency_money_amount_12 | null` to `public_signed_currency_money_amount_5 | null`.
    - Property `public_paycheck_currency_totals.reimbursements` type changed from `public_currency_money_amount_14` to `public_currency_money_amount_8`.
    - Property `public_paycheck_currency_totals.workerTaxes` type changed from `public_currency_money_amount_15` to `public_signed_currency_money_amount_6`.
    - Property `public_paycheck_currency_totals.employerTaxes` type changed from `public_currency_money_amount_16` to `public_signed_currency_money_amount_7`.
    - Property `public_paycheck_currency_totals.preTaxDeductions` type changed from `public_currency_money_amount_17` to `public_currency_money_amount_9`.
    - Property `public_paycheck_currency_totals.postTaxDeductions` type changed from `public_currency_money_amount_18` to `public_currency_money_amount_10`.
    - Property `public_paycheck_currency_totals.workerBenefitContributions` type changed from `public_currency_money_amount_19` to `public_currency_money_amount_11`.
    - Property `public_paycheck_currency_totals.employerBenefitContributions` type changed from `public_currency_money_amount_20` to `public_currency_money_amount_12`.
    - Property `public_paycheck_year_to_date_money_amount.amount` validation changed (`minimum` none → `-9007199254740991`, `maximum` none → `9007199254740991`).
    - Property `public_paycheck_year_to_date_money_amount_1.amount` validation changed (`minimum` none → `-9007199254740991`, `maximum` none → `9007199254740991`).
    - Property `public_paycheck_year_to_date_money_amount_2.amount` validation changed (`minimum` none → `-9007199254740991`, `maximum` none → `9007199254740991`).
    - Property `public_paycheck_year_to_date_money_amount_3.amount` validation changed (`minimum` none → `-9007199254740991`, `maximum` none → `9007199254740991`).
    - Property `public_paycheck_year_to_date_money_amount_4.amount` validation changed (`minimum` none → `-9007199254740991`, `maximum` none → `9007199254740991`).
    - Property `public_paycheck_year_to_date_money_amount_5.amount` validation changed (`minimum` none → `-9007199254740991`, `maximum` none → `9007199254740991`).
    - Property `public_payroll_money_amount.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_paycheck_source_rate.amount` type changed from `public_payroll_money_amount_1 & unknown` to `public_payroll_money_amount & unknown`.
    - Property `public_paycheck_earning.amount` type changed from `public_payroll_money_amount` to `public_signed_payroll_money_amount`.
    - Property `public_payroll_money_amount_1.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_paycheck_reimbursement.amount` type changed from `public_payroll_money_amount_2` to `public_payroll_money_amount_1`.
    - Property `public_payroll_money_amount_2.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_paycheck_deduction.amount` type changed from `public_payroll_money_amount_3` to `public_payroll_money_amount_2`.
    - Property `public_payroll_money_amount_3.amount` validation changed (`maximum` none → `9007199254740991`).
    - Property `public_payroll_money_amount_4.amount` validation changed (`maximum` none → `9007199254740991`).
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
    - Property `public_health_plan.type` shape changed (`enum(medical | dental | vision | …)`).
    - Property `public_benefit_deduction.type` shape changed (`enum(medical | dental | vision | …)`).
    - Property `public_benefit_deduction_1.type` shape changed (`enum(medical | dental | vision | …)`).
    - Property `public_paycheck_benefit.type` shape changed (`enum(medical | dental | vision | …) | null`).
* **api:** 4 breaking changes to the SDK surface.
    - Property `public_health_plan.type` shape changed (`enum(medical | dental | vision | …)`).
    - Property `public_benefit_deduction.type` shape changed (`enum(medical | dental | vision | …)`).
    - Property `public_benefit_deduction_1.type` shape changed (`enum(medical | dental | vision | …)`).
    - Property `public_paycheck_benefit.type` shape changed (`enum(medical | dental | vision | …) | null`).
* **api:** Schema `public_retirement_plan_provider` shape changed.
* **api:** `409` error response of `offers.resend` changed from `invalid_offer_status_error_encoded` to `application/json`.
* **api:** Property `public_paycheck_earning.type` shape changed (`enum(hourly | salaried | overtime | …)`).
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
* **api:** Property `public_paycheck_worker.workerType` shape changed (`enum(us_w2 | us_1099 | global_contractor | …)`).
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
* **api:** Property `public_paycheck_earning.type` type changed from `enum(hourly | salaried | overtime | …)` to `enum(hourly | salaried | overtime | …)`.
* **api:** Property `public_health_plan.type` type changed from `enum(medical | dental | vision | …)` to `enum(medical | dental | vision | …)`.
* **api:** Property `invalid_offer_status_error_encoded.status` type changed from `enum(draft | sent | accepted | …)` to `enum(draft | sent | accepted | …)`.
* **api:** Property `missing_required_company_permissions_encoded.requiredPermissions` type changed from `Array<object>` to `Array<object>`.
* **api:** Property `public_paycheck_worker.workerType` type changed from `enum(us_w2 | us_1099 | global_contractor)` to `enum(us_w2 | us_1099 | global_contractor | …)`.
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

## [0.4.0](https://github.com/TeamWarp/warp-cli/compare/v0.3.0...v0.4.0) (2026-09-03)


### ⚠ BREAKING CHANGES

* **api:** 110 breaking changes to the SDK surface.
    - Renamed SDK from `WarpApi` to `Warp`.
    - URL of environment `production` changed from `https://api.joinwarp.com` to `https://api.joinwarp.com/public`.
    - Response of `customFields.update` changed from `objects` to `none`.
    - Response of `customFields.archive` changed from `objects` to `none`.
    - Response of `customFields.updateOption` changed from `objects_3` to `none`.
    - Response of `customFields.archiveOption` changed from `objects_3` to `none`.
    - Response of `customFields.upsertValue` changed from `objects_4` to `none`.
    - Response of `offers.void` changed from `objects_5` to `none`.
    - Response of `offers.extendDeadline` changed from `objects_5` to `none`.
    - Response of `offers.resend` changed from `objects_5` to `none`.
    - Response of `timeOff.policies.get` changed from `objects_9` to `none`.
    - Response of `workers.get` changed from `objects_10` to `none`.
    - Property `public_worker_compensation.payRateId` type changed from `string` to `string`.
    - Property `public_worker_compensation.per` type changed from `public_pay_rate_per` to `public_pay_rate_per & string`.
    - Property `public_worker_compensation.amount` type changed from `string` to `integer`.
    - Property `public_worker_compensation.currency` type changed from `union` to `enum(USD | AUD | BGN | …)`.
    - Property `public_money_amount.amount` type changed from `string` to `integer`.
    - Property `public_money_amount.currency` type changed from `union` to `enum(USD | AUD | BGN | …)`.
    - Property `public_health_plan_carrier.id` type changed from `string` to `string`.
    - Property `public_health_plan.id` type changed from `string` to `string`.
    - Property `public_health_plan.effectiveStartDate` type changed from `string` to `string`.
    - Property `public_health_plan.effectiveEndDate` type changed from `string | null` to `string | null`.
    - Property `missing_required_company_permissions_encoded.requiredPermissions` type changed from `Array<object>` to `Array<object>`.
    - Property `health_plan_not_found_error_encoded.id` type changed from `string` to `string`.
    - Property `public_retirement_plan.id` type changed from `string` to `string`.
    - Property `public_retirement_plan.effectiveStartDate` type changed from `string` to `string`.
    - Property `public_retirement_plan.effectiveEndDate` type changed from `string | null` to `string | null`.
    - Property `retirement_plan_not_found_error_encoded.id` type changed from `string` to `string`.
    - Property `public_worker_reference.id` type changed from `string` to `string`.
    - Property `health_plan_reference.id` type changed from `string` to `string`.
    - Property `retirement_plan_reference.id` type changed from `string` to `string`.
    - Property `percentage_contribution.percentage` type changed from `string | union_1` to `number | enum(Infinity | -Infinity | NaN)`.
    - Property `public_benefit_deduction.id` type changed from `string` to `string`.
    - Property `public_benefit_deduction.effectiveStartDate` type changed from `string` to `string`.
    - Property `public_benefit_deduction.effectiveEndDate` type changed from `string | null` to `string | null`.
    - Property `benefit_deduction_not_found_error_encoded.id` type changed from `string` to `string`.
    - Property `custom_field_not_found_error_encoded.id` type changed from `string` to `string`.
    - Property `custom_field_option_not_found_error_encoded.id` type changed from `string` to `string`.
    - Property `custom_field_option_in_use_error_encoded.id` type changed from `string` to `string`.
    - Property `custom_field_worker_not_found_error_encoded.id` type changed from `string` to `string`.
    - Property `department_already_exists_encoded.id` type changed from `union_11` to `string | null`.
    - Property `department_not_found_encoded.id` type changed from `string` to `string`.
    - Property `workplace_not_found_encoded.id` type changed from `string` to `string`.
    - Property `manager_not_found_error_encoded.id` type changed from `string` to `string`.
    - Property `offer_not_found_error_encoded.id` type changed from `string` to `string`.
    - Property `invalid_offer_status_error_encoded.id` type changed from `string` to `string`.
    - Property `invalid_offer_status_error_encoded.status` type changed from `union_12` to `enum(draft | sent | accepted | …)`.
    - Property `public_pay_rate.id` type changed from `string` to `string`.
    - Property `public_pay_rate.amount` type changed from `string` to `integer`.
    - Property `public_pay_rate.currency` type changed from `union` to `enum(USD | AUD | BGN | …)`.
    - Property `public_pay_rate.effectiveStartDate` type changed from `string | null` to `string | null`.
    - Property `public_pay_rate.effectiveEndDate` type changed from `string | null` to `string | null`.
    - Property `pay_rate_not_found_error_encoded.id` type changed from `string` to `string`.
    - Property `time_off_policy_not_found_encoded.id` type changed from `union_19` to `string | number | enum(Infinity | -Infinity | NaN)`.
    - Property `time_off_request_not_found_error_encoded.id` type changed from `string | number | union_1` to `string | number | enum(Infinity | -Infinity | NaN)`.
    - Property `worker_not_found_error_encoded.id` type changed from `string` to `string`.
    - Property `office_work_location.workplaceId` type changed from `string` to `string`.
    - Property `invalid_worker_status_error_encoded.id` type changed from `string` to `string`.
    - Property `cannot_delete_worker_encoded.id` type changed from `string` to `string`.
    - Property `workplace_already_exists_encoded.id` type changed from `union_33` to `string | null`.
    - Property `address_invalid_encoded.suggestedAlternative` type changed from `object | null` to `object | null`.
    - Removed schema `union`.
    - Removed schema `union_1`.
    - Removed schema `union_2`.
    - Removed schema `union_3`.
    - Removed schema `objects_1`.
    - Removed schema `union_4`.
    - Removed schema `union_5`.
    - Removed schema `union_6`.
    - Removed schema `union_7`.
    - Removed schema `union_8`.
    - Removed schema `objects`.
    - Removed schema `union_9`.
    - Removed schema `objects_2`.
    - Removed schema `union_10`.
    - Removed schema `objects_3`.
    - Removed schema `objects_4`.
    - Removed schema `union_11`.
    - Removed schema `union_12`.
    - Removed schema `union_13`.
    - Removed schema `objects_6`.
    - Removed schema `union_14`.
    - Removed schema `objects_7`.
    - Removed schema `union_15`.
    - Removed schema `union_16`.
    - Removed schema `union_17`.
    - Removed schema `union_18`.
    - Removed schema `objects_8`.
    - Removed schema `objects_5`.
    - Removed schema `objects_9`.
    - Removed schema `union_19`.
    - Removed schema `union_20`.
    - Removed schema `union_21`.
    - Removed schema `union_22`.
    - Removed schema `union_23`.
    - Removed schema `union_24`.
    - Removed schema `union_25`.
    - Removed schema `union_26`.
    - Removed schema `union_27`.
    - Removed schema `union_28`.
    - Removed schema `union_29`.
    - Removed schema `union_30`.
    - Removed schema `union_31`.
    - Removed schema `union_32`.
    - Removed schema `objects_10`.
    - Removed schema `union_33`.
    - Removed schema `union_34`.
    - Removed schema `union_35`.
    - Removed schema `objects_11`.
    - Removed webhook `Unwrap` (`offer:voided`).
* **api:** 8 breaking changes to the SDK surface.
    - Property `missing_required_company_permissions_encoded.requiredPermissions` type changed from `Array<object>` to `Array<object>`.
    - Property `objects_4.value` type changed from `object | object | object | object | object | object | object | object` to `object | object | object | object | object | object | object | object`.
    - Property `objects_6.contractorDetails` type changed from `object | null` to `object | null`.
    - Schema `union_15` shape changed.
    - Schema `union_16` shape changed.
    - Schema `union_17` shape changed.
    - Property `objects_8.basePay` type changed from `object` to `object`.
    - Property `address_invalid_encoded.suggestedAlternative` type changed from `object | null` to `object | null`.
* **api:** `422` error response of `offers.create` changed from `invalid_expiration_time_error_encoded` to `application/json`.
* **api:** 2 breaking changes to the SDK surface.
    - Added required body field `voidReason` to `offers.void`.
    - Added required request body to `offers.void`.
* **api:** 8 breaking changes to the SDK surface.
    - Property `missing_required_company_permissions_encoded.requiredPermissions` type changed from `Array<object>` to `Array<object>`.
    - Property `objects_4.value` type changed from `object | object | object | object | object | object | object | object` to `object | object | object | object | object | object | object | object`.
    - Property `objects_6.contractorDetails` type changed from `object | null` to `object | null`.
    - Schema `union_15` shape changed.
    - Schema `union_16` shape changed.
    - Schema `union_17` shape changed.
    - Property `objects_8.basePay` type changed from `object` to `object`.
    - Property `address_invalid_encoded.suggestedAlternative` type changed from `object | null` to `object | null`.
* **api:** Schema `union_20` shape changed.
* **api:** 5 breaking changes to the SDK surface.
    - Added required property `public_worker_compensation.per`.
    - Removed required property `public_worker_compensation.basis`.
    - Added required property `public_pay_rate.per`.
    - Removed required property `public_pay_rate.basis`.
    - Removed schema `public_pay_rate_basis`.
* **api:** 2 breaking changes to the SDK surface.
    - Renamed SDK from `Warp` to `WarpApi`.
    - Removed operation `benefits.deductions.retrieve` (`GET /v1/benefits/deductions/{id}`).
* **api:** Removed operation `benefits.deductions.get` (`GET /v1/benefits/deductions/{id}`).
* **api:** 2 breaking changes to the SDK surface.
    - Schema `public_pay_rate_basis` shape changed.
    - Added required property `public_worker_compensation.basis`.
* **api:** 4 breaking changes to the SDK surface.
    - Removed operation `customFields.retrieve` (`GET /v1/custom_fields/{id}`).
    - Removed operation `timeOff.policies.timeOffGet` (`GET /v1/time_off/policies`).
    - Removed operation `timeOff.policies.timeOffGet2` (`GET /v1/time_off/policies/{id}`).
    - Removed operation `workers.retrieve` (`GET /v1/workers/{id}`).
* **api:** 2 breaking changes to the SDK surface.
    - Added required property `public_pay_rate.worker`.
    - Removed required property `public_pay_rate.workerId`.
* **api:** 8 breaking changes to the SDK surface.
    - Removed operation `payRates.list` (`GET /v1/pay_rates`).
    - Removed operation `payRates.retrieve` (`GET /v1/pay_rates/{id}`).
    - Removed operation `timeOff.policies.list` (`GET /v1/time_off/policies`).
    - Removed operation `timeOff.policies.get` (`GET /v1/time_off/policies/{id}`).
    - Removed schema `public_pay_rate_type`.
    - Removed schema `public_pay_rate_basis`.
    - Removed schema `public_pay_rate`.
    - Removed schema `pay_rate_not_found_error_encoded`.
* **api:** 7 breaking changes to the SDK surface.
    - Removed operation `timeOff.policies.timeOffGet` (`GET /v1/time_off/policies`).
    - Removed operation `timeOff.policies.timeOffGet2` (`GET /v1/time_off/policies/{id}`).
    - Schema `union_32` shape changed.
    - Added required property `objects_10.compensation`.
    - Schema `union_33` changed from `enum(remote | office)` to `string | null`.
    - Schema `union_34` shape changed.
    - Property `workplace_already_exists_encoded.id` type changed from `union_32` to `union_33`.
* **api:** 3 breaking changes to the SDK surface.
    - Property `objects_6.email` type changed from `string` to `string<email>`.
    - Schema `union_28` shape changed.
    - Property `objects_10.email` type changed from `string` to `string<email>`.
* **api:** 214 breaking changes to the SDK surface.
    - query param `limit` on `benefits.healthPlans.list` is now required.
    - query param `statuses` on `benefits.healthPlans.list` is now required.
    - Serialization or defaults of query param `statuses` on `benefits.healthPlans.list` changed.
    - `401` error response of `benefits.healthPlans.list` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `benefits.healthPlans.list` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `benefits.healthPlans.get` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `benefits.healthPlans.get` changed from `health_plan_not_found_error` to `health_plan_not_found_error_encoded`.
    - `429` error response of `benefits.healthPlans.get` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - query param `limit` on `benefits.retirementPlans.list` is now required.
    - query param `statuses` on `benefits.retirementPlans.list` is now required.
    - Serialization or defaults of query param `statuses` on `benefits.retirementPlans.list` changed.
    - `401` error response of `benefits.retirementPlans.list` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `benefits.retirementPlans.list` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `benefits.retirementPlans.get` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `benefits.retirementPlans.get` changed from `retirement_plan_not_found_error` to `retirement_plan_not_found_error_encoded`.
    - `429` error response of `benefits.retirementPlans.get` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - query param `limit` on `benefits.deductions.list` is now required.
    - query param `statuses` on `benefits.deductions.list` is now required.
    - Serialization or defaults of query param `statuses` on `benefits.deductions.list` changed.
    - `401` error response of `benefits.deductions.list` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `benefits.deductions.list` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `benefits.deductions.get` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `benefits.deductions.get` changed from `benefit_deduction_not_found_error` to `benefit_deduction_not_found_error_encoded`.
    - `429` error response of `benefits.deductions.get` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `customFields.list` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `customFields.list` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `400` error response of `customFields.create` changed from `application/json` to `invalid_custom_field_operation_error_encoded`.
    - `401` error response of `customFields.create` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `customFields.create` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `customFields.retrieve` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `customFields.retrieve` changed from `custom_field_not_found_error` to `custom_field_not_found_error_encoded`.
    - `429` error response of `customFields.retrieve` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - Response of `customFields.update` changed from `none` to `objects`.
    - `400` error response of `customFields.update` changed from `application/json` to `invalid_custom_field_operation_error_encoded`.
    - `401` error response of `customFields.update` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `customFields.update` changed from `custom_field_not_found_error` to `custom_field_not_found_error_encoded`.
    - `409` error response of `customFields.update` changed from `custom_field_already_exists_error` to `custom_field_already_exists_error_encoded`.
    - `429` error response of `customFields.update` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - Response of `customFields.archive` changed from `none` to `objects`.
    - `401` error response of `customFields.archive` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `customFields.archive` changed from `custom_field_not_found_error` to `custom_field_not_found_error_encoded`.
    - `429` error response of `customFields.archive` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `400` error response of `customFields.createOption` changed from `application/json` to `invalid_custom_field_operation_error_encoded`.
    - `401` error response of `customFields.createOption` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `customFields.createOption` changed from `custom_field_not_found_error` to `custom_field_not_found_error_encoded`.
    - `409` error response of `customFields.createOption` changed from `custom_field_option_already_exists_error` to `custom_field_option_already_exists_error_encoded`.
    - `429` error response of `customFields.createOption` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - Response of `customFields.updateOption` changed from `none` to `objects_3`.
    - `400` error response of `customFields.updateOption` changed from `application/json` to `invalid_custom_field_operation_error_encoded`.
    - `401` error response of `customFields.updateOption` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `customFields.updateOption` changed from `custom_field_option_not_found_error` to `custom_field_option_not_found_error_encoded`.
    - `409` error response of `customFields.updateOption` changed from `custom_field_option_already_exists_error` to `custom_field_option_already_exists_error_encoded`.
    - `429` error response of `customFields.updateOption` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `customFields.deleteOption` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `customFields.deleteOption` changed from `custom_field_option_not_found_error` to `custom_field_option_not_found_error_encoded`.
    - `409` error response of `customFields.deleteOption` changed from `custom_field_option_in_use_error` to `custom_field_option_in_use_error_encoded`.
    - `429` error response of `customFields.deleteOption` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - Response of `customFields.archiveOption` changed from `none` to `objects_3`.
    - `401` error response of `customFields.archiveOption` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `customFields.archiveOption` changed from `custom_field_option_not_found_error` to `custom_field_option_not_found_error_encoded`.
    - `429` error response of `customFields.archiveOption` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `customFields.listValues` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `customFields.listValues` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - Response of `customFields.upsertValue` changed from `none` to `objects_4`.
    - `401` error response of `customFields.upsertValue` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `customFields.upsertValue` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `customFields.clearValue` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `customFields.clearValue` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - query param `limit` on `departments.list` is now required.
    - `401` error response of `departments.list` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `departments.list` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `departments.create` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `409` error response of `departments.create` changed from `department_already_exists` to `department_already_exists_encoded`.
    - `429` error response of `departments.create` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `departments.update` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `departments.update` changed from `department_not_found` to `department_not_found_encoded`.
    - `409` error response of `departments.update` changed from `department_already_exists` to `department_already_exists_encoded`.
    - `429` error response of `departments.update` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - query param `limit` on `offers.list` is now required.
    - `401` error response of `offers.list` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `offers.list` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `offers.create` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `422` error response of `offers.create` changed from `invalid_expiration_time_error` to `invalid_expiration_time_error_encoded`.
    - `429` error response of `offers.create` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - Response of `offers.void` changed from `none` to `objects_5`.
    - `401` error response of `offers.void` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `offers.void` changed from `offer_not_found_error` to `offer_not_found_error_encoded`.
    - `409` error response of `offers.void` changed from `invalid_offer_status_error` to `invalid_offer_status_error_encoded`.
    - `429` error response of `offers.void` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - Response of `offers.extendDeadline` changed from `none` to `objects_5`.
    - `401` error response of `offers.extendDeadline` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `offers.extendDeadline` changed from `offer_not_found_error` to `offer_not_found_error_encoded`.
    - `409` error response of `offers.extendDeadline` changed from `invalid_offer_status_error` to `invalid_offer_status_error_encoded`.
    - `422` error response of `offers.extendDeadline` changed from `invalid_expiration_time_error` to `invalid_expiration_time_error_encoded`.
    - `429` error response of `offers.extendDeadline` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - Response of `offers.resend` changed from `none` to `objects_5`.
    - `401` error response of `offers.resend` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `offers.resend` changed from `offer_not_found_error` to `offer_not_found_error_encoded`.
    - `409` error response of `offers.resend` changed from `invalid_offer_status_error` to `invalid_offer_status_error_encoded`.
    - `429` error response of `offers.resend` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - query param `limit` on `timeOff.listAssignments` is now required.
    - `401` error response of `timeOff.listAssignments` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `timeOff.listAssignments` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - query param `limit` on `timeOff.listBalances` is now required.
    - `401` error response of `timeOff.listBalances` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `timeOff.listBalances` changed from `time_off_policy_not_found` to `time_off_policy_not_found_encoded`.
    - `429` error response of `timeOff.listBalances` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - query param `limit` on `timeOff.listRequests` is now required.
    - `401` error response of `timeOff.listRequests` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `timeOff.listRequests` changed from `time_off_request_not_found_error` to `time_off_request_not_found_error_encoded`.
    - `429` error response of `timeOff.listRequests` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - query param `limit` on `timeOff.policies.timeOffGet` is now required.
    - `401` error response of `timeOff.policies.timeOffGet` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `timeOff.policies.timeOffGet` changed from `time_off_policy_not_found` to `time_off_policy_not_found_encoded`.
    - `429` error response of `timeOff.policies.timeOffGet` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - Response of `timeOff.policies.timeOffGet2` changed from `none` to `objects_9`.
    - `401` error response of `timeOff.policies.timeOffGet2` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `timeOff.policies.timeOffGet2` changed from `time_off_policy_not_found` to `time_off_policy_not_found_encoded`.
    - `429` error response of `timeOff.policies.timeOffGet2` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - query param `limit` on `workers.list` is now required.
    - `401` error response of `workers.list` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `workers.list` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - Response of `workers.retrieve` changed from `none` to `objects_10`.
    - `401` error response of `workers.retrieve` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `workers.retrieve` changed from `worker_not_found_error` to `worker_not_found_error_encoded`.
    - `429` error response of `workers.retrieve` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `workers.delete` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `workers.delete` changed from `worker_not_found_error` to `worker_not_found_error_encoded`.
    - `409` error response of `workers.delete` changed from `cannot_delete_worker` to `cannot_delete_worker_encoded`.
    - `429` error response of `workers.delete` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `400` error response of `workers.createEmployee` changed from `application/json` to `state_registration_required_encoded`.
    - `401` error response of `workers.createEmployee` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `workers.createEmployee` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `workers.createContractor` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `workers.createContractor` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `workers.invite` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `workers.invite` changed from `worker_not_found_error` to `worker_not_found_error_encoded`.
    - `429` error response of `workers.invite` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - query param `limit` on `workplaces.list` is now required.
    - `401` error response of `workplaces.list` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `429` error response of `workplaces.list` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `400` error response of `workplaces.create` changed from `application/json` to `address_invalid_encoded`.
    - `401` error response of `workplaces.create` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `409` error response of `workplaces.create` changed from `workplace_already_exists` to `workplace_already_exists_encoded`.
    - `429` error response of `workplaces.create` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - `401` error response of `workplaces.update` changed from `api_key_unauthorized` to `api_key_unauthorized_encoded`.
    - `404` error response of `workplaces.update` changed from `workplace_not_found` to `workplace_not_found_encoded`.
    - `409` error response of `workplaces.update` changed from `workplace_already_exists` to `workplace_already_exists_encoded`.
    - `429` error response of `workplaces.update` changed from `rate_limit_exceeded` to `rate_limit_exceeded_encoded`.
    - Property `public_money_amount.amount` type changed from `integer` to `string`.
    - Property `public_money_amount.currency` type changed from `enum(USD | AUD | BGN | …)` to `union`.
    - Property `public_health_plan_carrier.id` type changed from `string` to `string`.
    - Property `public_health_plan.id` type changed from `string` to `string`.
    - Property `public_health_plan.effectiveStartDate` type changed from `string` to `string`.
    - Property `public_health_plan.effectiveEndDate` type changed from `string | null` to `string | null`.
    - Property `public_health_plan.createdAt` type changed from `date` to `string`.
    - Property `public_health_plan.updatedAt` type changed from `date` to `string`.
    - Property `public_retirement_plan.id` type changed from `string` to `string`.
    - Property `public_retirement_plan.effectiveStartDate` type changed from `string` to `string`.
    - Property `public_retirement_plan.effectiveEndDate` type changed from `string | null` to `string | null`.
    - Property `public_retirement_plan.createdAt` type changed from `date` to `string`.
    - Property `public_retirement_plan.updatedAt` type changed from `date` to `string`.
    - Property `public_worker_reference.id` type changed from `string` to `string`.
    - Property `health_plan_reference.id` type changed from `string` to `string`.
    - Property `retirement_plan_reference.id` type changed from `string` to `string`.
    - Property `percentage_contribution.percentage` type changed from `number` to `string | union_1`.
    - Property `public_benefit_deduction.id` type changed from `string` to `string`.
    - Property `public_benefit_deduction.effectiveStartDate` type changed from `string` to `string`.
    - Property `public_benefit_deduction.effectiveEndDate` type changed from `string | null` to `string | null`.
    - Property `public_benefit_deduction.createdAt` type changed from `date_from_string` to `string`.
    - Property `public_benefit_deduction.updatedAt` type changed from `date_from_string` to `string`.
    - Property `office_work_location.workplaceId` type changed from `string` to `string`.
    - Removed schema `date`.
    - Removed schema `http_api_decode_error`.
    - Removed schema `issue`.
    - Removed schema `property_key`.
    - Removed schema `internal_server_error`.
    - Removed schema `api_key_unauthorized`.
    - Removed schema `rate_limit_exceeded`.
    - Removed schema `date_time_utc`.
    - Removed schema `missing_required_company_permissions`.
    - Removed schema `api_not_enabled`.
    - Removed schema `health_plan_not_found_error`.
    - Removed schema `retirement_plan_not_found_error`.
    - Removed schema `date_from_string`.
    - Removed schema `benefit_deduction_not_found_error`.
    - Removed schema `trimmed`.
    - Removed schema `non_empty_trimmed_string`.
    - Removed schema `invalid_custom_field_operation_error`.
    - Removed schema `custom_field_already_exists_error`.
    - Removed schema `custom_field_option_already_exists_error`.
    - Removed schema `custom_field_not_found_error`.
    - Removed schema `custom_field_option_not_found_error`.
    - Removed schema `custom_field_option_in_use_error`.
    - Removed schema `invalid_custom_field_value_error`.
    - Removed schema `custom_field_worker_not_found_error`.
    - Removed schema `department_already_exists`.
    - Removed schema `department_not_found`.
    - Removed schema `invalid_expiration_time_error`.
    - Removed schema `workplace_not_found`.
    - Removed schema `manager_not_found_error`.
    - Removed schema `offer_not_found_error`.
    - Removed schema `invalid_offer_status_error`.
    - Removed schema `time_off_policy_not_found`.
    - Removed schema `time_off_request_not_found_error`.
    - Removed schema `worker_not_found_error`.
    - Removed schema `state_registration_required`.
    - Removed schema `pay_schedule_not_configured`.
    - Removed schema `subscription_limit_error`.
    - Removed schema `invalid_worker_status_error`.
    - Removed schema `worker_already_exists_error`.
    - Removed schema `cannot_delete_worker`.
    - Removed schema `address_invalid`.
    - Removed schema `workplace_already_exists`.
* **api:** 6 breaking changes to the SDK surface.
    - Removed operation `benefits.healthPlans.benefitsList` (`GET /v1/benefits/health_plans`).
    - Removed operation `benefits.healthPlans.benefitsGet` (`GET /v1/benefits/health_plans/{id}`).
    - Removed operation `benefits.retirementPlans.benefitsList` (`GET /v1/benefits/retirement_plans`).
    - Removed operation `benefits.retirementPlans.benefitsGet` (`GET /v1/benefits/retirement_plans/{id}`).
    - Removed operation `benefits.deductions.benefitsList` (`GET /v1/benefits/deductions`).
    - Removed operation `benefits.deductions.benefitsGet` (`GET /v1/benefits/deductions/{id}`).
* **api:** Renamed SDK from `WarpApi` to `Warp`.
* **api:** 20 breaking changes to the SDK surface.
    - Removed operation `customWorkerFields.list` (`GET /v1/custom-worker-fields`).
    - Removed operation `customWorkerFields.create` (`POST /v1/custom-worker-fields`).
    - Removed operation `customWorkerFields.retrieve` (`GET /v1/custom-worker-fields/{id}`).
    - Removed operation `customWorkerFields.update` (`PATCH /v1/custom-worker-fields/{id}`).
    - Removed operation `customWorkerFields.archive` (`POST /v1/custom-worker-fields/{id}/archive`).
    - Removed operation `customWorkerFields.createOption` (`POST /v1/custom-worker-fields/{id}/options`).
    - Removed operation `customWorkerFields.updateOption` (`PATCH /v1/custom-worker-field-options/{id}`).
    - Removed operation `customWorkerFields.deleteOption` (`DELETE /v1/custom-worker-field-options/{id}`).
    - Removed operation `customWorkerFields.archiveOption` (`POST /v1/custom-worker-field-options/{id}/archive`).
    - Removed operation `customWorkerFields.listValues` (`GET /v1/worker-custom-field-values`).
    - Removed operation `customWorkerFields.upsertValue` (`PUT /v1/worker-custom-field-values`).
    - Removed operation `customWorkerFields.clearValue` (`DELETE /v1/worker-custom-field-values`).
    - Removed schema `invalid_custom_worker_field_operation`.
    - Removed schema `custom_worker_field_already_exists`.
    - Removed schema `custom_worker_field_option_already_exists`.
    - Removed schema `custom_worker_field_not_found`.
    - Removed schema `custom_worker_field_option_not_found`.
    - Removed schema `custom_worker_field_option_in_use`.
    - Removed schema `invalid_custom_worker_field_value`.
    - Removed schema `custom_worker_field_worker_not_found`.
* **api:** 86 breaking changes to the SDK surface.
    - Renamed SDK from `Warp` to `WarpApi`.
    - `400` error response of `departments.list` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `departments.list` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `429` error response of `departments.list` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `departments.create` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `departments.create` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `409` error response of `departments.create` changed from `DepartmentAlreadyExists` to `department_already_exists`.
    - `429` error response of `departments.create` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `departments.update` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `departments.update` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `departments.update` changed from `DepartmentNotFound` to `department_not_found`.
    - `409` error response of `departments.update` changed from `DepartmentAlreadyExists` to `department_already_exists`.
    - `429` error response of `departments.update` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `timeOff.listAssignments` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `timeOff.listAssignments` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `429` error response of `timeOff.listAssignments` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `timeOff.listBalances` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `timeOff.listBalances` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `timeOff.listBalances` changed from `TimeOffPolicyNotFound` to `time_off_policy_not_found`.
    - `429` error response of `timeOff.listBalances` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `timeOff.listRequests` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `timeOff.listRequests` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `timeOff.listRequests` changed from `TimeOffRequestNotFoundError` to `time_off_request_not_found_error`.
    - `429` error response of `timeOff.listRequests` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workers.list` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workers.list` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `429` error response of `workers.list` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workers.retrieve` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workers.retrieve` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `workers.retrieve` changed from `WorkerNotFoundError` to `worker_not_found_error`.
    - `429` error response of `workers.retrieve` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workers.delete` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workers.delete` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `workers.delete` changed from `WorkerNotFoundError` to `worker_not_found_error`.
    - `409` error response of `workers.delete` changed from `CannotDeleteWorker` to `cannot_delete_worker`.
    - `429` error response of `workers.delete` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `401` error response of `workers.createEmployee` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `429` error response of `workers.createEmployee` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workers.createContractor` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workers.createContractor` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `429` error response of `workers.createContractor` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workers.invite` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workers.invite` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `workers.invite` changed from `WorkerNotFoundError` to `worker_not_found_error`.
    - `429` error response of `workers.invite` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workplaces.list` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workplaces.list` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `429` error response of `workplaces.list` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `401` error response of `workplaces.create` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `409` error response of `workplaces.create` changed from `WorkplaceAlreadyExists` to `workplace_already_exists`.
    - `429` error response of `workplaces.create` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workplaces.update` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workplaces.update` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `workplaces.update` changed from `WorkplaceNotFound` to `workplace_not_found`.
    - `409` error response of `workplaces.update` changed from `WorkplaceAlreadyExists` to `workplace_already_exists`.
    - `429` error response of `workplaces.update` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - Removed operation `timeOff.policies.list` (`GET /v1/time_off/policies`).
    - Removed operation `timeOff.policies.retrieve` (`GET /v1/time_off/policies/{id}`).
    - Removed schema `Date`.
    - Removed schema `HttpApiDecodeError`.
    - Removed schema `Issue`.
    - Removed schema `PropertyKey`.
    - Removed schema `InternalServerError`.
    - Removed schema `ApiKeyUnauthorized`.
    - Removed schema `RateLimitExceeded`.
    - Removed schema `DateTimeUtc`.
    - Removed schema `MissingRequiredCompanyPermissions`.
    - Removed schema `ApiNotEnabled`.
    - Removed schema `Trimmed`.
    - Removed schema `DepartmentAlreadyExists`.
    - Removed schema `DepartmentNotFound`.
    - Removed schema `ManagerNotFoundError`.
    - Removed schema `TimeOffPolicyNotFound`.
    - Removed schema `TimeOffRequestNotFoundError`.
    - Removed schema `WorkerNotFoundError`.
    - Removed schema `OfficeWorkLocation`.
    - Removed schema `RemoteWorkLocation`.
    - Removed schema `StateRegistrationRequired`.
    - Removed schema `WorkplaceNotFound`.
    - Removed schema `PayScheduleNotConfigured`.
    - Removed schema `SubscriptionLimitError`.
    - Removed schema `InvalidWorkerStatusError`.
    - Removed schema `WorkerAlreadyExistsError`.
    - Removed schema `CannotDeleteWorker`.
    - Removed schema `AddressInvalid`.
    - Removed schema `WorkplaceAlreadyExists`.
* **api:** Property `MissingRequiredCompanyPermissions.requiredPermissions` type changed from `Array<object>` to `Array<object>`.

### Features

* **api:** add body field voidReason on offers.void (+2 more changes) ([6657151](https://github.com/TeamWarp/warp-cli/commit/6657151a4e0e4318951b857324880a002a840f55))
* **api:** add operation customFields.list (+20 more changes) ([4c3349a](https://github.com/TeamWarp/warp-cli/commit/4c3349aa778bd0dd58a31195c35c12968b829ea6))
* **api:** add operation payRates.list (+5 more changes) ([4d13e61](https://github.com/TeamWarp/warp-cli/commit/4d13e618a5a0c992ec9a12720521b56251e7b2df))
* **api:** add property public_pay_rate.worker (+1 more change) ([bcbcd60](https://github.com/TeamWarp/warp-cli/commit/bcbcd60422a7e1a432c2d2ef009b9949d79d27cb))
* **api:** add schema public_money_amount (+1 more change) ([e73d4d3](https://github.com/TeamWarp/warp-cli/commit/e73d4d320e6dd8c864a5246b1bf4c698aa67ad05))
* **api:** initial SDK generation ([13093cf](https://github.com/TeamWarp/warp-cli/commit/13093cf7fd3c65bea6a3cb55b2fb878923fa6b1e))
* **api:** remove operation benefits.deductions.get (+1 more change) ([46c5eed](https://github.com/TeamWarp/warp-cli/commit/46c5eed16e87e47bd22a26ae24d7fc26a54196b5))
* **api:** remove operation customFields.retrieve (+7 more changes) ([afb56d5](https://github.com/TeamWarp/warp-cli/commit/afb56d5b5c62b12432c6f46500ac91da1c4e4fbf))
* **api:** remove operation customWorkerFields.list (+19 more changes) ([da27e58](https://github.com/TeamWarp/warp-cli/commit/da27e58b3431fcc6e8812bd72978c3d3372248ab))
* **api:** remove operation payRates.list (+9 more changes) ([38d04c7](https://github.com/TeamWarp/warp-cli/commit/38d04c7d5ab35a4edbd70ff84e4416bab653defe))
* **api:** update 422 error response on offers.create (+2 more changes) ([9426076](https://github.com/TeamWarp/warp-cli/commit/9426076d38d9a2f49d2d072a40bc318ddb27367c))
* **api:** update property objects_6.email (+2 more changes) ([297c5d6](https://github.com/TeamWarp/warp-cli/commit/297c5d6f31adde7b7197d8f043e8dffde98e11fe))
* **api:** update schema public_pay_rate_basis (+1 more change) ([d28daff](https://github.com/TeamWarp/warp-cli/commit/d28daff5db67d17dd687d84966766256276be8b5))
* **api:** update schema union_20 ([bd50f30](https://github.com/TeamWarp/warp-cli/commit/bd50f305972a451048b101ea4a429bfcaef59933))
* **api:** update SDK name (+145 more changes) ([782be8c](https://github.com/TeamWarp/warp-cli/commit/782be8cc0350782cfb1e93c33097eccc741d28d6))
* **api:** update SDK name (+2 more changes) ([3d7660e](https://github.com/TeamWarp/warp-cli/commit/3d7660e0cc476b7c06fdc1d624a2da07fb1c7732))
* **api:** update SDK name (+222 more changes) ([65861a4](https://github.com/TeamWarp/warp-cli/commit/65861a479255960829b416736eb09b438e951ab3))
* **api:** update SDK name (+27 more changes) ([a52f6de](https://github.com/TeamWarp/warp-cli/commit/a52f6de987000729ad2602ed62c2862336fedfde))
* **api:** update SDK surface (14 changes) ([2900529](https://github.com/TeamWarp/warp-cli/commit/2900529e79e143ede8d419a8050f10df2c8026e0))
* **api:** update SDK surface (18 changes) ([fdfaf04](https://github.com/TeamWarp/warp-cli/commit/fdfaf04f84b1fb2521581c632a500cfbe948d1b3))
* **api:** update SDK surface (2 changes) ([c37e2e3](https://github.com/TeamWarp/warp-cli/commit/c37e2e3d586536e1b91b5735a2306b66ea5011e3))
* **api:** update SDK surface (329 changes) ([570311e](https://github.com/TeamWarp/warp-cli/commit/570311e64526c400057a029349811778a2ef1040))
* **api:** update SDK surface (7 changes) ([8e0814e](https://github.com/TeamWarp/warp-cli/commit/8e0814ed79c22c10654c5e782b9768fe4356b04b))
* **api:** update SDK surface (8 changes) ([8a88c5e](https://github.com/TeamWarp/warp-cli/commit/8a88c5e9bda33be0b94057c0665b4ac3cc76a353))
* **api:** update SDK surface (9 changes) ([a242326](https://github.com/TeamWarp/warp-cli/commit/a2423265799d1886a57cfba705fc3dc17a51be84))


### Chores

* **api:** regenerate SDK ([d460f2b](https://github.com/TeamWarp/warp-cli/commit/d460f2b61c3dbcc0a65a93ff47e70f0ab1a69c95))
* **api:** regenerate SDK ([973905a](https://github.com/TeamWarp/warp-cli/commit/973905a356f909fff9c70be3dcb3bd6a1ed68073))
* **api:** regenerate SDK ([420a49a](https://github.com/TeamWarp/warp-cli/commit/420a49a05ba100769cc252527df1b5fd90797300))
* **api:** regenerate SDK ([f2708e6](https://github.com/TeamWarp/warp-cli/commit/f2708e6776554280b9ab47ab79328e9e2d563ecd))
* **api:** regenerate SDK ([8bcae7d](https://github.com/TeamWarp/warp-cli/commit/8bcae7daa9fe464614b9390bfe70ac974eb3e2a1))
* **api:** update generated SDK content ([d309867](https://github.com/TeamWarp/warp-cli/commit/d30986700b5622ef94e48cd2391eb587c605f930))
* **api:** update generated SDK content ([92594a0](https://github.com/TeamWarp/warp-cli/commit/92594a098dcd0f48c761d3f262d6fff470209009))
* **api:** update generated SDK content ([2665935](https://github.com/TeamWarp/warp-cli/commit/26659350c01d6df9e1c7fc02e7cd04c7a1108949))
* **api:** update generated SDK content ([9219a65](https://github.com/TeamWarp/warp-cli/commit/9219a65aabc10fb630fb52968c46eda0d8f6407e))
* **api:** update generated SDK content ([6245868](https://github.com/TeamWarp/warp-cli/commit/62458683315ecac9c557a0616a73a3df00db70fb))
* **api:** update generated SDK content ([260ae69](https://github.com/TeamWarp/warp-cli/commit/260ae692bc4916fb5050f7c55bb1971f9ad1598d))
* **api:** update generated SDK content ([51b29bb](https://github.com/TeamWarp/warp-cli/commit/51b29bb892e220f2c41fb9ec6346ce2e28bb9997))
* **api:** update generated SDK content ([6e6b2b5](https://github.com/TeamWarp/warp-cli/commit/6e6b2b56feb60fda87a44396ff9b1d9f95c5c1c9))
* **api:** update generated SDK content ([0c25cb4](https://github.com/TeamWarp/warp-cli/commit/0c25cb411e4248be0324351c3c965d990bda706f))
* **api:** update generated SDK content ([af3ad4e](https://github.com/TeamWarp/warp-cli/commit/af3ad4ed93bc0a7b51e2ff97c391fe6c0222b6c6))
* set the release manifest to 0.3.0 ([16ecd4e](https://github.com/TeamWarp/warp-cli/commit/16ecd4e4a2826413160bbca9f3e2c29f13a822a9))

## [0.2.0](https://github.com/TeamWarp/warp-cli/compare/v0.1.0...v0.2.0) (2026-08-03)


### ⚠ BREAKING CHANGES

* **api:** 20 breaking changes to the SDK surface.
    - Removed operation `customWorkerFields.list` (`GET /v1/custom-worker-fields`).
    - Removed operation `customWorkerFields.create` (`POST /v1/custom-worker-fields`).
    - Removed operation `customWorkerFields.retrieve` (`GET /v1/custom-worker-fields/{id}`).
    - Removed operation `customWorkerFields.update` (`PATCH /v1/custom-worker-fields/{id}`).
    - Removed operation `customWorkerFields.archive` (`POST /v1/custom-worker-fields/{id}/archive`).
    - Removed operation `customWorkerFields.createOption` (`POST /v1/custom-worker-fields/{id}/options`).
    - Removed operation `customWorkerFields.updateOption` (`PATCH /v1/custom-worker-field-options/{id}`).
    - Removed operation `customWorkerFields.deleteOption` (`DELETE /v1/custom-worker-field-options/{id}`).
    - Removed operation `customWorkerFields.archiveOption` (`POST /v1/custom-worker-field-options/{id}/archive`).
    - Removed operation `customWorkerFields.listValues` (`GET /v1/worker-custom-field-values`).
    - Removed operation `customWorkerFields.upsertValue` (`PUT /v1/worker-custom-field-values`).
    - Removed operation `customWorkerFields.clearValue` (`DELETE /v1/worker-custom-field-values`).
    - Removed schema `invalid_custom_worker_field_operation`.
    - Removed schema `custom_worker_field_already_exists`.
    - Removed schema `custom_worker_field_option_already_exists`.
    - Removed schema `custom_worker_field_not_found`.
    - Removed schema `custom_worker_field_option_not_found`.
    - Removed schema `custom_worker_field_option_in_use`.
    - Removed schema `invalid_custom_worker_field_value`.
    - Removed schema `custom_worker_field_worker_not_found`.
* **api:** 86 breaking changes to the SDK surface.
    - Renamed SDK from `Warp` to `WarpApi`.
    - `400` error response of `departments.list` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `departments.list` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `429` error response of `departments.list` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `departments.create` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `departments.create` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `409` error response of `departments.create` changed from `DepartmentAlreadyExists` to `department_already_exists`.
    - `429` error response of `departments.create` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `departments.update` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `departments.update` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `departments.update` changed from `DepartmentNotFound` to `department_not_found`.
    - `409` error response of `departments.update` changed from `DepartmentAlreadyExists` to `department_already_exists`.
    - `429` error response of `departments.update` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `timeOff.listAssignments` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `timeOff.listAssignments` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `429` error response of `timeOff.listAssignments` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `timeOff.listBalances` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `timeOff.listBalances` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `timeOff.listBalances` changed from `TimeOffPolicyNotFound` to `time_off_policy_not_found`.
    - `429` error response of `timeOff.listBalances` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `timeOff.listRequests` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `timeOff.listRequests` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `timeOff.listRequests` changed from `TimeOffRequestNotFoundError` to `time_off_request_not_found_error`.
    - `429` error response of `timeOff.listRequests` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workers.list` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workers.list` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `429` error response of `workers.list` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workers.retrieve` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workers.retrieve` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `workers.retrieve` changed from `WorkerNotFoundError` to `worker_not_found_error`.
    - `429` error response of `workers.retrieve` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workers.delete` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workers.delete` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `workers.delete` changed from `WorkerNotFoundError` to `worker_not_found_error`.
    - `409` error response of `workers.delete` changed from `CannotDeleteWorker` to `cannot_delete_worker`.
    - `429` error response of `workers.delete` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `401` error response of `workers.createEmployee` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `429` error response of `workers.createEmployee` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workers.createContractor` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workers.createContractor` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `429` error response of `workers.createContractor` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workers.invite` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workers.invite` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `workers.invite` changed from `WorkerNotFoundError` to `worker_not_found_error`.
    - `429` error response of `workers.invite` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workplaces.list` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workplaces.list` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `429` error response of `workplaces.list` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `401` error response of `workplaces.create` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `409` error response of `workplaces.create` changed from `WorkplaceAlreadyExists` to `workplace_already_exists`.
    - `429` error response of `workplaces.create` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - `400` error response of `workplaces.update` changed from `HttpApiDecodeError` to `http_api_decode_error`.
    - `401` error response of `workplaces.update` changed from `ApiKeyUnauthorized` to `api_key_unauthorized`.
    - `404` error response of `workplaces.update` changed from `WorkplaceNotFound` to `workplace_not_found`.
    - `409` error response of `workplaces.update` changed from `WorkplaceAlreadyExists` to `workplace_already_exists`.
    - `429` error response of `workplaces.update` changed from `RateLimitExceeded` to `rate_limit_exceeded`.
    - Removed operation `timeOff.policies.list` (`GET /v1/time_off/policies`).
    - Removed operation `timeOff.policies.retrieve` (`GET /v1/time_off/policies/{id}`).
    - Removed schema `Date`.
    - Removed schema `HttpApiDecodeError`.
    - Removed schema `Issue`.
    - Removed schema `PropertyKey`.
    - Removed schema `InternalServerError`.
    - Removed schema `ApiKeyUnauthorized`.
    - Removed schema `RateLimitExceeded`.
    - Removed schema `DateTimeUtc`.
    - Removed schema `MissingRequiredCompanyPermissions`.
    - Removed schema `ApiNotEnabled`.
    - Removed schema `Trimmed`.
    - Removed schema `DepartmentAlreadyExists`.
    - Removed schema `DepartmentNotFound`.
    - Removed schema `ManagerNotFoundError`.
    - Removed schema `TimeOffPolicyNotFound`.
    - Removed schema `TimeOffRequestNotFoundError`.
    - Removed schema `WorkerNotFoundError`.
    - Removed schema `OfficeWorkLocation`.
    - Removed schema `RemoteWorkLocation`.
    - Removed schema `StateRegistrationRequired`.
    - Removed schema `WorkplaceNotFound`.
    - Removed schema `PayScheduleNotConfigured`.
    - Removed schema `SubscriptionLimitError`.
    - Removed schema `InvalidWorkerStatusError`.
    - Removed schema `WorkerAlreadyExistsError`.
    - Removed schema `CannotDeleteWorker`.
    - Removed schema `AddressInvalid`.
    - Removed schema `WorkplaceAlreadyExists`.
* **api:** Property `MissingRequiredCompanyPermissions.requiredPermissions` type changed from `Array<object>` to `Array<object>`.

### Features

* **api:** add operation customFields.list (+20 more changes) ([4c3349a](https://github.com/TeamWarp/warp-cli/commit/4c3349aa778bd0dd58a31195c35c12968b829ea6))
* **api:** initial SDK generation ([13093cf](https://github.com/TeamWarp/warp-cli/commit/13093cf7fd3c65bea6a3cb55b2fb878923fa6b1e))
* **api:** remove operation customWorkerFields.list (+19 more changes) ([da27e58](https://github.com/TeamWarp/warp-cli/commit/da27e58b3431fcc6e8812bd72978c3d3372248ab))
* **api:** update contact email ([2ebd7dd](https://github.com/TeamWarp/warp-cli/commit/2ebd7dd83f53a49ae7552b8e3f135affef1e6c26))
* **api:** update import names to warp ([1c92288](https://github.com/TeamWarp/warp-cli/commit/1c922880681e393a7c7491f99f5d8914bdd91cae))
* **api:** update SDK name (+145 more changes) ([782be8c](https://github.com/TeamWarp/warp-cli/commit/782be8cc0350782cfb1e93c33097eccc741d28d6))
* **api:** update SDK surface (2 changes) ([c37e2e3](https://github.com/TeamWarp/warp-cli/commit/c37e2e3d586536e1b91b5735a2306b66ea5011e3))


### Chores

* **api:** regenerate SDK ([f2708e6](https://github.com/TeamWarp/warp-cli/commit/f2708e6776554280b9ab47ab79328e9e2d563ecd))
* **api:** regenerate SDK ([8bcae7d](https://github.com/TeamWarp/warp-cli/commit/8bcae7daa9fe464614b9390bfe70ac974eb3e2a1))
* **api:** update generated SDK content ([51b29bb](https://github.com/TeamWarp/warp-cli/commit/51b29bb892e220f2c41fb9ec6346ce2e28bb9997))
* **api:** update generated SDK content ([6e6b2b5](https://github.com/TeamWarp/warp-cli/commit/6e6b2b56feb60fda87a44396ff9b1d9f95c5c1c9))
* **api:** update generated SDK content ([0c25cb4](https://github.com/TeamWarp/warp-cli/commit/0c25cb411e4248be0324351c3c965d990bda706f))
* **api:** update generated SDK content ([af3ad4e](https://github.com/TeamWarp/warp-cli/commit/af3ad4ed93bc0a7b51e2ff97c391fe6c0222b6c6))
