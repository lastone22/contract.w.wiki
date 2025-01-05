contract = w3.eth.contract(address=contract_address, abi=contract_abi)

# get input
input_data = transaction["input"]

# input data
func_obj, func_params = contract.decode_function_input(input_data)

# param
print(f"Function called: {func_obj.fn_name}")
print(f"Function parameters: {func_params}")