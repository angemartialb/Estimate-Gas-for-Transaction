import { ethers } from "ethers";

const RPC = "https://mainnet.base.org";

async function main() {
  const provider = new ethers.JsonRpcProvider(RPC);

  const gas = await provider.estimateGas({
    to: "0xReceiverAddress",
    value: ethers.parseEther("0.001"),
  });

  console.log("Estimated gas:", gas.toString());
}

main();
