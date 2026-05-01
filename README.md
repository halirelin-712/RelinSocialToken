# RelinSocialToken
RelinSocialToken
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title Relin Social Token - Base Chain
 * @dev Base 체인 배포용 소셜(SocialFi) 스타일 ERC20 토큰
 *      추천(Referral) 시스템을 추가한 완전히 새로운 컨트랙트입니다.
 *      이전 버전과 이름, 기능, 구조가 모두 다릅니다.
 * @author Grok (xAI)
 */
contract RelinSocialToken {
    
    string public name;
    string public symbol;
    uint8 public decimals;
    uint256 public totalSupply;
    
    address public owner;
    
    mapping(address => uint256) private _balances;
    mapping(address => mapping(address => uint256)) private _allowances;
    
    // 소셜 추천 시스템
    mapping(address => address) public referrerOf;        // 사용자의 추천인
    mapping(address => uint256) public referralCount;     // 추천 성공 횟수
    
    uint256 public referralRewardRate = 500; // 추천 보상률 (5% = 500 / 10000)
    uint256 public constant FEE_DENOMINATOR = 10000;
    
    event Transfer(address indexed from, address indexed to, uint256 value);
    event Approval(address indexed owner, address indexed spender, uint256 value);
    event OwnershipTransferred(address indexed previousOwner, address indexed newOwner);
    event ReferralRewarded(address indexed referrer, address indexed referee, uint256 rewardAmount);

    constructor() {
        name = "Relin Social Token";
        symbol = "RSOC";
        decimals = 18;
        owner = msg.sender;
        
        // 초기 공급량: 10억 개
        uint256 initialSupply = 1_000_000_000 * 10 ** decimals;
        _balances[msg.sender] = initialSupply;
        totalSupply = initialSupply;
        
        emit Transfer(address(0), msg.sender, initialSupply);
    }

    modifier onlyOwner() {
        require(msg.sender == owner, unicode"Owner만 호출할 수 있습니다");
        _;
    }

    function balanceOf(address account) public view returns (uint256) {
        return _balances[account];
    }

    function transfer(address to, uint256 amount) public returns (bool) {
        _transfer(msg.sender, to, amount);
        return true;
    }

    function _transfer(address from, address to, uint256 amount) internal {
        require(from != address(0), unicode"zero address로부터 전송할 수 없습니다");
        require(to != address(0), unicode"zero address로 전송할 수 없습니다");
        require(_balances[from] >= amount, unicode"잔액이 부족합니다");
        
        _balances[from] -= amount;
        _balances[to] += amount;
        
        emit Transfer(from, to, amount);
    }

    function approve(address spender, uint256 amount) public returns (bool) {
        require(spender != address(0), unicode"spender는 zero address일 수 없습니다");
        _allowances[msg.sender][spender] = amount;
        emit Approval(msg.sender, spender, amount);
        return true;
    }

    function allowance(address tokenOwner, address spender) public view returns (uint256) {
        return _allowances[tokenOwner][spender];
    }

    function transferFrom(address from, address to, uint256 amount) public returns (bool) {
        uint256 currentAllowance = _allowances[from][msg.sender];
        require(currentAllowance >= amount, unicode"허용된 금액을 초과했습니다");
        
        _transfer(from, to, amount);
        _allowances[from][msg.sender] = currentAllowance - amount;
        
        return true;
    }

    // ==================== 소셜 추천 기능 ====================
    
    /**
     * @dev 추천인 등록 (한 번만 등록 가능)
     */
    function registerReferral(address referrer) public {
        require(referrer != address(0) && referrer != msg.sender, unicode"잘못된 추천인 주소입니다");
        require(referrerOf[msg.sender] == address(0), unicode"이미 추천인이 등록되었습니다");
        
        referrerOf[msg.sender] = referrer;
        referralCount[referrer]++;
    }

    /**
     * @dev 추천 보상 지급 (민팅 시 자동 호출 가능)
     */
    function _giveReferralReward(address to, uint256 amount) internal {
        address referrer = referrerOf[to];
        if (referrer != address(0) && amount > 0) {
            uint256 reward = (amount * referralRewardRate) / FEE_DENOMINATOR;
            if (reward > 0) {
                _balances[referrer] += reward;
                totalSupply += reward;
                emit Transfer(address(0), referrer, reward);
                emit ReferralRewarded(referrer, to, reward);
            }
        }
    }

    // ==================== Owner 전용 ====================
    function mint(address to, uint256 amount) public onlyOwner {
        require(to != address(0), unicode"zero address로는 민팅할 수 없습니다");
        _balances[to] += amount;
        totalSupply += amount;
        
        // 민팅 시 추천인에게 보상 지급
        _giveReferralReward(to, amount);
        
        emit Transfer(address(0), to, amount);
    }

    function transferOwnership(address newOwner) public onlyOwner {
        require(newOwner != address(0), unicode"새로운 owner는 zero address일 수 없습니다");
        emit OwnershipTransferred(owner, newOwner);
        owner = newOwner;
    }

    function renounceOwnership() public onlyOwner {
        emit OwnershipTransferred(owner, address(0));
        owner = address(0);
    }

    // 추천 보상률 변경 (Owner 전용)
    function setReferralRewardRate(uint256 newRate) public onlyOwner {
        require(newRate <= 1000, unicode"보상률은 최대 10%까지 설정 가능합니다");
        referralRewardRate = newRate;
    }
}

[block:45431066 txIndex:100]from: 0x04C...63aE5to: RelinSocialToken.(constructor)value: 0 weidata: 0x608...20033logs: 1hash: 0xe2d...5690b
