## 네이밍 규칙
### 컴포넌트: PascalCase
```jsx
// ✅ 올바른 예시
const UserProfile = () => {
    return <div>사용자 프로필</div>;
};

const MenuCard = ({ menu, onSelect }) => {
    return (
        <div className="menu-card">
            <h3>{menu.name}</h3>
            <p>{menu.price}</p>
        </div>
    );
};

// ❌ 잘못된 예시
const userProfile = () => { };
const menu_card = () => { };
```
### 변수 및 함수: camelCase
```jsx
const OrderPage = () => {
    // 상태 변수
    const [orderList, setOrderList] = useState([]);

    // 이벤트 핸들러: handle~ 접두사
    const handleMenuSelect = (menu) => {
        setSelectedMenu(menu);
    };
    
    // API 호출 함수
    const fetchMenuList = async () => {
        const response = await fetch('/api/menus');
        const menuData = await response.json();
        setMenuList(menuData);
    };
};
```
### 파일명 규칙
```jsx
// ✅ 컴포넌트 파일: PascalCase
UserProfile.jsx
MenuCard.jsx
OrderForm.jsx

// ✅ 유틸리티/서비스 파일: camelCase
authUtils.js
apiService.js
dateFormatter.js

// ✅ 페이지 파일: kebab-case (Next.js 라우팅)
user-profile.jsx
menu-list.jsx
order-history.jsx
```
## [참고] 컴포넌트 구조
### 함수형 컴포넌트 구조
```jsx
mport React, { useState, useEffect } from 'react';
import { apiService } from '../utils/apiService';

const MenuList = ({ category, onMenuSelect }) => {
    // 1. 상태 관리
    const [menus, setMenus] = useState([]);
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState(null);
    
    // 2. 부수 효과
    useEffect(() => {
        fetchMenus();
    }, [category]);
    
    // 3. 이벤트 핸들러
    const handleMenuClick = (menu) => {
        onMenuSelect && onMenuSelect(menu);
    };
    
    // 4. 내부 함수
    const fetchMenus = async () => {
        setLoading(true);
        setError(null);
        
        try {
            const response = await apiService.getMenusByCategory(category);
            setMenus(response.data);
        } catch (err) {
            setError('메뉴를 불러오는데 실패했습니다.');
        } finally {
            setLoading(false);
        }
    };
    
    // 5. 조건부 렌더링
    if (loading) return <div>로딩 중...</div>;
    if (error) return <div className="error">{error}</div>;
    
    // 6. 메인 렌더링
    return (
        <div className="menu-list">
            {menus.map(menu => (
                <div 
                    key={menu.id}
                    className="menu-item"
                    onClick={() => handleMenuClick(menu)}
                >
                    <h3>{menu.name}</h3>
                    <p>{menu.price.toLocaleString()}원</p>
                </div>
            ))}
        </div>
    );
};

export default MenuList;
```
### TypeScript 사용 시 Props 타입 정의
```jsx
interface MenuCardProps {
    menu: {
        id: number;
        name: string;
        price: number;
        description?: string;
    };
    onSelect: (menu: Menu) => void;
    isSelected?: boolean;
}

const MenuCard: React.FC<MenuCardProps> = ({ 
    menu, 
    onSelect, 
    isSelected = false 
}) => {
    return (
        <div 
            className={`menu-card ${isSelected ? 'selected' : ''}`}
            onClick={() => onSelect(menu)}
        >
            <h3>{menu.name}</h3>
            <p>{menu.price.toLocaleString()}원</p>
            {menu.description && <p className="description">{menu.description}</p>}
        </div>
    );
};
```