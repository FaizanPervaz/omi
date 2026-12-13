# Parked language units go back to recovery

#28410. The recovery sweep no longer parks a language-guarded hold that never had a recovery
attempt; it dispatches it. A default-off, scoped pass returns already parked units of that kind to
ordinary language recovery, never at or past day 59 of the staged input. Contract:
[batch pipeline](../batch-pipeline.md); operator steps:
[language recovery](../../runbooks/batch-language-recovery.md#parked-never-attempted-units).
Tests: [parked language recovery](../../../tests/unit/test_batch_parked_language_recovery.py).
