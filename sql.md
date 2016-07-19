
select wallet_account.*, ifnull(sum(wallet_statement.Amount), 0) historySumCoin 
from heart_wallet_account wallet_account left join heart_wallet_statement wallet_statement 
on wallet_account.AccountID =wallet_statement.AccountID  AND wallet_statement.ContractType=24 
where wallet_account.AccountID='4028819a-4dc7ad9d-014d-d12a927d-0216'  group by wallet_account.AccountID